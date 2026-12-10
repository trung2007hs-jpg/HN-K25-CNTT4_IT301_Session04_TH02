# Phân tích: tiết kiệm tích lũy Techcombank

## 1. Input / Output

| Chức năng | Đầu vào | Kết quả | Trường hợp sai / đặc biệt |
|---|---|---|---|
| Nhập tiền gửi và lãi suất | Tiền, lãi suất dạng chuỗi | Lưu tiền gốc và lãi suất; in xác nhận. | Báo lỗi đúng thông báo từ `parse_money` hoặc `parse_rate`; quay lại menu. |
| `balance_after` | `principal`, `rate_bp`, `months` dạng `int` | Số dư sau số tháng yêu cầu. | `months = 0` trả tiền gốc; lãi tháng bằng 0 thì số dư giữ nguyên. |
| `months_to_reach` | Tiền gốc, lãi suất, mục tiêu dạng `int` | Trả số tháng ít nhất để đạt mục tiêu. | Đã đạt mục tiêu trả `0`; số dư không tăng báo `Số dư không tăng, không bao giờ đạt mục tiêu`; quá 600 tháng báo `Cần hơn 600 tháng để đạt mục tiêu`. |
| `yearly_table` | Tiền gốc, lãi suất, số năm dạng `int` | List số dư cuối mỗi năm. | `years = 0` trả `[]`; đầu vào menu ngoài giới hạn báo lỗi. |
| Menu | Lựa chọn dạng chuỗi | Chạy chức năng tương ứng; lựa chọn 5 thoát. | Chức năng 2–4 khi chưa nhập thông tin: `Chưa nhập tiền gửi và lãi suất (chức năng 1).`; lựa chọn sai in lỗi và hỏi lại. |

Tiền và lãi suất sai dùng thông báo của `parse_money`/`parse_rate`. Số tháng phải từ 1 đến 600; số năm từ 1 đến 50. Lãi tháng được tính bằng `số dư * rate_bp // 120000`.

## 2. Luồng chương trình

1. Hiện menu và đọc lựa chọn.
2. Chức năng 1: nhập, kiểm tra rồi lưu tiền gửi và lãi suất.
3. Chức năng 2–4: nếu chưa có thông tin thì báo yêu cầu nhập chức năng 1; nếu đã có thì đọc tham số, kiểm tra và gọi hàm tính tương ứng.
4. Khi dữ liệu sai, in `Lỗi: <thông báo>` rồi quay lại menu.
5. Chọn 5 thì in lời chào và kết thúc.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| `balance_after` | Còn 0 tháng: trả số dư hiện tại. | Tính lãi tháng, cộng vào số dư rồi gọi lại với số tháng giảm 1. | Số tháng giảm dần về 0. |
| `months_to_reach` | Mục tiêu đã đạt: trả số tháng hiện tại. | Tính số dư tháng kế tiếp rồi gọi lại với số tháng tăng 1. | Mỗi bước tăng số dư hoặc tháng; nếu lãi tháng bằng 0 thì báo lỗi ngay, và quá 600 tháng thì dừng bằng lỗi. |
| `yearly_table` | Còn 0 năm: trả `[]`. | Tính số dư sau 12 tháng, rồi ghép số dư đó với kết quả các năm còn lại. | Số năm giảm 1 mỗi lần gọi. |

## 4. Độ sâu đệ quy và giới hạn 600 tháng

`months_to_reach` chỉ được phép đi đến 600 tháng. Nếu sau 600 tháng chưa đạt mục tiêu, hàm báo lỗi trước khi gọi sâu hơn; tối đa khoảng 601 tầng tính cả lời gọi ban đầu. Mức này thấp hơn giới hạn đệ quy mặc định khoảng 1.000 của Python, nên tránh `RecursionError`.

Lãi suất 0% hoặc tiền lãi làm tròn thành 0 khiến số dư không đổi. Phải kiểm tra trường hợp này trước bước gọi lại; nếu không, mục tiêu cao hơn sẽ gây đệ quy vô hạn.
