# Phân tích và thiết kế: hoạt động mới nhất trước

## 1. Input / Output

| Hàm                         | Đầu vào (kiểu dữ liệu)    | Trả về khi hợp lệ     | Trả về trong các bẫy                        |
| --------------------------- | ------------------------- | --------------------- | ------------------------------------------- |
| `latest_first_v1(events)`   | List sự kiện              | List đảo ngược thứ tự | List rỗng trả `[]`                          |
| `latest_first_v2(events)`   | List sự kiện              | List đảo ngược thứ tự | List rỗng trả `[]`                          |
| `recent_message(events, k)` | List sự kiện, số nguyên k | k sự kiện mới nhất    | k <= 0 trả `[]`, k > số phần tử lấy toàn bộ |

## 2. Giải pháp 1

**Ý tưởng:** Duyệt danh sách từ đầu đến cuối, sử dụng `insert(0, i)` để chèn từng phần tử vào đầu danh sách mới.

**Minh họa trên ví dụ ở mục 1:**

events = ["A", "B", "C", "D"]

- Thêm A → [A]
- Thêm B → [B, A]
- Thêm C → [C, B, A]
- Thêm D → [D, C, B, A]

Kết quả: ["D", "C", "B", "A"]

**Mã giả:**

- Tạo danh sách result rỗng.
- Duyệt từng phần tử trong events.
- Chèn phần tử hiện tại vào đầu result bằng insert(0, phần tử).
- Trả về result.

## 3. Giải pháp 2

**Ý tưởng:** Duyệt danh sách từ cuối về đầu, sử dụng append() để thêm từng phần tử vào cuối danh sách mới.

**Minh họa trên ví dụ ở mục 1:**

events = ["A", "B", "C", "D"]

- Lấy D → [D]
- Lấy C → [D, C]
- Lấy B → [D, C, B]
- Lấy A → [D, C, B, A]

Kết quả: ["D", "C", "B", "A"]

**Mã giả:**

- Tạo danh sách result rỗng.
- Duyệt chỉ số từ len(events) - 1 về 0.
- Lấy phần tử tại chỉ số hiện tại.
- Dùng append() thêm vào cuối result.
- Trả về result.

## 4. Đo thời gian và số thao tác

| Kích thước | Giải pháp 1 (giây) | Giải pháp 2 (giây) | Số thao tác GP1               | Số thao tác GP2   |
| ---------- | ------------------ | ------------------ | ----------------------------- | ----------------- |
| 100        | Phụ thuộc máy đo   | Phụ thuộc máy đo   | 100 lần chèn + dịch chuyển    | 100 lần append    |
| 1.000      | Phụ thuộc máy đo   | Phụ thuộc máy đo   | 1.000 lần chèn + dịch chuyển  | 1.000 lần append  |
| 10.000     | Phụ thuộc máy đo   | Phụ thuộc máy đo   | 10.000 lần chèn + dịch chuyển | 10.000 lần append |

**Phiên bản Python và máy đo:** Chưa đo thực tế, sử dụng Python và máy tính đang chạy bài tập để benchmark.

## 5. So sánh

| Tiêu chí             | Giải pháp 1        | Giải pháp 2                  |
| -------------------- | ------------------ | ---------------------------- |
| Thời gian (Big-O)    | O(n²)              | O(n)                         |
| Bộ nhớ phụ (Big-O)   | O(n)               | O(n)                         |
| Kết quả đo           | Chậm hơn khi n lớn | Nhanh hơn khi n lớn          |
| Dễ đọc, dễ bảo trì   | Dễ hiểu            | Dễ hiểu                      |
| Phù hợp với bối cảnh | Danh sách nhỏ      | Danh sách lớn, nhiều sự kiện |

**Giải pháp được chọn và lý do:**

Chọn giải pháp 2 vì có độ phức tạp thời gian O(n), nhanh hơn giải pháp 1 có độ phức tạp O(n²). Việc sử dụng append() giúp tránh phải dịch chuyển các phần tử mỗi lần chèn, phù hợp khi danh sách có nhiều sự kiện.

## 6. Chạy tay

| Bước    | Giải pháp 1             | Giải pháp 2             |
| ------- | ----------------------- | ----------------------- |
| Ban đầu | result = []             | result = []             |
| 1       | insert A → [A]          | append D → [D]          |
| 2       | insert B → [B, A]       | append C → [D, C]       |
| 3       | insert C → [C, B, A]    | append B → [D, C, B]    |
| 4       | insert D → [D, C, B, A] | append A → [D, C, B, A] |

**Số tham chiếu phải dịch:**

- Giải pháp 1: 6 tham chiếu (3 + 2 + 1).
- Giải pháp 2: 0 tham chiếu (không phải dịch chuyển phần tử cũ).
