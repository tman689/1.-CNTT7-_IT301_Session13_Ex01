# Phân tích lỗi: danh bạ tài xế

## 1. Chạy tay kịch bản (mã hiện tại)

Mã hiện tại: `h = h + ord(ch)`. Mã ký tự: `T`=84, `X`=88, `0`=48, `1`=49.

| Ký tự | h của TX1001 | h của TX1010 |
|-------|-------------:|-------------:|
| T     | 84           | 84           |
| X     | 172          | 172          |
| 1     | 221          | 221          |
| 0     | 269          | 269          |
| 0 / 1 | 317 (thêm `0`) | 318 (thêm `1`) |
| 1 / 0 | 366 (thêm `1`) | 366 (thêm `0`) |

Cả hai mã đều cho h = 366, và 366 % 8 = 6 nên cùng nằm ở ô 6.

**Vì sao cùng h?** Hàm hiện tại chỉ cộng mã các ký tự. Phép cộng có tính giao hoán nên mọi hoán vị của cùng một tập ký tự đều cho cùng tổng. TX1001 và TX1010 cùng gồm T, X, 1, 1, 0, 0 nên h bằng nhau.

## 2. Khoảng giá trị của h và số ô tối đa được dùng

Mã gồm `T`, `X` và 5 chữ số, mỗi chữ số có mã từ 48 đến 57:

- nhỏ nhất: 84 + 88 + 5 × 48 = **412**
- lớn nhất: 84 + 88 + 5 × 57 = **457**

Vậy h chỉ nằm trong [412, 457] (46 giá trị). Nhưng dòng `return h % 8` còn ép chỉ số về 0..7, nên **tối đa 8 ô** được dùng, dù bảng có 16 hay 32.768 ô. Ngay cả khi bỏ `% 8`, h cũng chỉ có tối đa 46 giá trị khác nhau, và 46 giá trị này lại vượt ngoài chỉ số hợp lệ của bảng 16 ô.

## 3. Dòng làm các ô từ 8 trở đi luôn rỗng

Dòng `return h % 8` trong `_index`: số 8 được viết cứng (bằng capacity mặc định) thay vì số ô thực của bảng.

Sửa thành:

```python
def _index(self, code):
    h = 0
    for ch in code:
        h = h * 31 + ord(ch)
    return h % self._capacity
```

Sửa này gồm hai chỗ: `h = h * 31 + ord(ch)` (đúng đặc tả, để thứ tự ký tự có ảnh hưởng) và `% self._capacity` (chỉ số luôn nằm trong 0..số ô − 1 của chính bảng).

## 4. Chạy tay hàm băm đúng (h % 16)

Lấy `% 16` sau mỗi bước (kết quả cuối không đổi vì phép nhân và cộng tương thích với phép chia dư):

| Ký tự | TX1001 | TX1010 |
|-------|-------:|-------:|
| T | 84 % 16 = 4 | 4 |
| X | (4×31+88) % 16 = 4 | 4 |
| 1 | (4×31+49) % 16 = 13 | 13 |
| 0 | (13×31+48) % 16 = 3 | 3 |
| 0 / 1 | (3×31+48) % 16 = 13 | (3×31+49) % 16 = 14 |
| 1 / 0 | (13×31+49) % 16 = **4** | (14×31+48) % 16 = **2** |

TX1001 vào ô 4, TX1010 vào ô 2, **không còn chung ô**. Kết quả này khớp với dòng "Ô của TX1001, TX1010, TX2100: 4 2 3" trong đề.

## 5. Ô dài nhất với 20.000 tài xế, trước và sau khi sửa

Chạy thử với 20.000 mã `TX00000`..`TX19999` trên bảng 32.768 ô (như test):

| | Mã hiện tại | Sau khi sửa |
|---|---:|---:|
| Số ô được dùng | 8 | 7.982 |
| Ô dài nhất | **2.506 cặp** | **7 cặp** |
| Số cặp so sánh trung bình mỗi lần `get` (mã có trong bảng) | khoảng **1.250** | khoảng **2,2** |

Trước khi sửa, 20.000 tài xế dồn vào 8 ô, mỗi ô khoảng 2.500 cặp, nên mỗi lần tra phải duyệt trung bình khoảng một nửa ô, gần như tìm trong list. Sau khi sửa, dữ liệu rải đều nên mỗi lần tra chỉ so sánh vài cặp.

## 6. Tính đúng hay tốc độ

`put` và `get` đều gọi cùng `_index`, nên cùng một mã luôn tới cùng một ô. Trong ô, hai hàm so sánh từng mã (`pair[0] == code`), nên mã khác nhau dù chung ô vẫn không bị lẫn: chaining chỉ cần hàm băm **nhất quán**, không cần hàm băm tốt, để trả đúng kết quả.

Vì vậy lỗi hàm băm không ảnh hưởng **tính đúng** mà chỉ ảnh hưởng **tốc độ**: nhiều mã dồn vào ít ô làm mỗi lần tra phải duyệt chuỗi dài. Đây là lý do test chức năng thông thường với ít dữ liệu vẫn xanh.

## 7. Tăng số ô mà quên sửa dòng return

Nếu tăng bảng từ 16 lên 32 ô nhưng `_index` vẫn `return h % 8` thì chỉ số vẫn chỉ nằm trong 0..7. Cả 24 ô mới (từ 8 đến 31) luôn rỗng, bộ nhớ tăng nhưng không có tác dụng, và tốc độ tra không cải thiện chút nào. Dùng `% self._capacity` thì việc tăng số ô tự có hiệu lực.

## 8. Bộ dữ liệu thử

Bảng 16 ô.

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---------|------------------|-------------|
| Hai mã hoán vị chữ số: `TX1001` và `TX1010` | Hai ô khác nhau: `_index` lần lượt 4 và 2 | 4 và 2 (trước khi sửa cùng là 6) |
| Mã có chỉ số lớn hơn 8: `TX1009` | Chỉ số 12 (nằm trong 0..15, lớn hơn 8) | 12 (trước khi sửa là 6) |
| Mã không có trong bảng: `get("TX9999", "không có")` | Trả `"không có"`, `_size` không đổi | Trả `"không có"` |
| Cập nhật tên mã đã có: `put("TX1001", "An")` rồi `put("TX1001", "An (ca tối)")` | `get("TX1001")` = `"An (ca tối)"`, `_size` chỉ tăng 1 (không thêm cặp trùng) | Đúng như mong đợi |

## Kết quả kiểm tra sau khi sửa

- `python danh_ba_tai_xe.py` in đúng 4 dòng của đề (4 2 3, 9 ô đang dùng, ô dài nhất 2 cặp).
- `pytest -q`: 5 passed.
