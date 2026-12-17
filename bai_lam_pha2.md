# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:*10*
- **Họ tên:*Vũ Minh Đức*
- **Lớp:*CNTT2*
- **Link repository:*https://github.com/vuminhd910-cmyk/HN_K25_CNTT2_CTDL_GT_H10.git*
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):* GEMINI*
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:* https://share.gemini.google/Xbbn1hTRfJ7T*

## 4.6. Máy rời hàng chờ

> Chấm trực tiếp trên file phonedoc/hang_doi.py (phương thức roi_hang).

- [x] roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file phonedoc/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

```text
..                                                                       [100%]
2 passed in 0.01s
```

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```text
TH1. Hàng rỗng, gọi roi_hang("BH-111")
   roi_hang trả False; to_list() = []; size() = 0; head is None: True; tail is None: True
TH2. Hàng chỉ có BH-111, máy đó rời hàng
   roi_hang trả True; to_list() = []; size() = 0; head is None: True; tail is None: True
TH3. Hàng BH-111, BH-222, BH-333; máy cuối rời hàng, sau đó thêm BH-444
   roi_hang trả True; to_list() = ['BH-111', 'BH-222']; size() = 2; head is None: False; tail is None: False
   Sau khi thêm BH-444: to_list() = ['BH-111', 'BH-222', 'BH-444']; size() = 3; head is None: False; tail is None: False
TH4. Hàng BH-111, BH-222; gọi roi_hang("BH-999") (không có trong hàng)
   roi_hang trả False; to_list() = ['BH-111', 'BH-222']; size() = 2; head is None: False; tail is None: False
```

| Trường hợp | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
|---|---|---|
| TH1. Hàng rỗng | Đúng | |
| TH2. Hàng chỉ có 1 máy, máy đó rời hàng | Đúng | |
| TH3. Máy cuối rời hàng, sau đó thêm 1 máy mới | Đúng | |
| TH4. Mã bảo hành không có trong hàng | Đúng | |

### b) Độ phức tạp của roi_hang

| Bước | Độ phức tạp (xấu nhất) | Lý do (một câu) |
|---|---|---|
| Tìm node có giá trị value | $O(n)$ | Trường hợp xấu nhất phải duyệt tuần tự qua cả $n$ node từ `head` đến cuối hàng nếu `value` nằm ở cuối hoặc không tồn tại. |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) | $O(1)$ | Chỉ cần cập nhật lại các con trỏ `next`, `head`/`tail` và giảm biến `_size` đi 1. |

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

Không giảm, độ phức tạp xấu nhất vẫn là $O(n)$ vì bước tìm node theo giá trị `value` vẫn phải duyệt tuần tự từ đầu đến cuối danh sách. Danh sách liên kết đôi chỉ giúp không cần lưu biến `prev` khi gỡ node. 