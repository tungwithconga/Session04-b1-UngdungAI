# BÀI 1: Phân tích & Lựa chọn Prompt tối ưu hóa mã nguồn

## 1. Đáp án lựa chọn

**Chọn phương án B.**

Phương án B là prompt tối ưu nhất vì nó nêu rõ vai trò của AI, mục tiêu cần thực hiện, ngữ cảnh của bài toán, các ràng buộc kỹ thuật và định dạng đầu ra mong muốn. Prompt này giúp AI hiểu chính xác rằng nhiệm vụ là tái cấu trúc mã Java bằng **guard clauses / return sớm**, đồng thời phải **giữ nguyên logic nghiệp vụ cũ**.

---

## 2. Phân tích phương án B theo 5 thành phần Prompt

### Vai trò

Phương án B yêu cầu AI:

> “Hãy đóng vai trò là một Java Senior Developer.”

Điều này giúp AI phản hồi theo góc nhìn của một lập trình viên Java có kinh nghiệm, chú ý đến Clean Code, khả năng bảo trì và tính đúng đắn của logic.

### Mục tiêu

Prompt nêu rõ nhiệm vụ:

> “Tái cấu trúc logic rẽ nhánh lồng nhau phức tạp của class DiscountService thành các câu lệnh điều kiện bảo vệ.”

Mục tiêu rất cụ thể: chuyển từ nhiều `if-else` lồng nhau sang dạng **guard clauses / return sớm**.

### Ngữ cảnh

Prompt xác định rõ đoạn code thuộc class:

> `DiscountService`

Đây là lớp xử lý tính toán chiết khấu hóa đơn. Việc nêu ngữ cảnh giúp AI hiểu đây là logic nghiệp vụ cần bảo toàn, không phải chỉ sửa hình thức code.

### Ràng buộc

Phương án B đưa ra các ràng buộc quan trọng:

* Giữ nguyên logic nghiệp vụ tính chiết khấu ban đầu.
* Không thay đổi kiểu dữ liệu đầu vào/đầu ra.
* Sử dụng Java 11.

Các ràng buộc này giúp tránh việc AI tự ý thay đổi cách tính, đổi method signature hoặc dùng cú pháp không phù hợp với phiên bản Java yêu cầu.

### Định dạng

Prompt yêu cầu:

> “Trình bày kết quả dưới dạng khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt.”

Định dạng đầu ra rõ ràng, giúp kết quả dễ đọc, dễ kiểm tra và phù hợp với yêu cầu bài tập.

---

## 3. Lý do loại trừ các phương án còn lại

### Phương án A

> “Tái cấu trúc code Java trên để nó đẹp hơn.”

Phương án A quá chung chung và thiếu định hướng. Cụm từ “đẹp hơn” không nêu rõ tiêu chí cụ thể, nên AI có thể chỉ đổi format, đổi tên biến hoặc chỉnh khoảng trắng mà không chuyển sang guard clauses.

Nhược điểm:

* Không có vai trò cụ thể.
* Không nêu rõ phải dùng guard clauses.
* Không yêu cầu giữ nguyên logic nghiệp vụ.
* Không nêu phiên bản Java.
* Không quy định định dạng đầu ra.

Vì vậy, phương án A dễ tạo ra kết quả không đúng trọng tâm đề bài.

### Phương án C

> “Hãy sửa code Java này, bỏ bớt if-else lồng nhau đi và sử dụng cấu trúc Java Stream API để viết ngắn gọn nhất có thể.”

Phương án C có mục tiêu “bỏ bớt if-else”, nhưng lại định hướng AI dùng **Java Stream API**. Đây là lựa chọn không phù hợp vì bài toán hiện tại là logic điều kiện đơn giản, không phải xử lý tập hợp dữ liệu.

Nhược điểm:

* Không đúng yêu cầu đề bài là dùng guard clauses.
* Stream API có thể làm code phức tạp hơn thay vì dễ đọc hơn.
* Dễ khiến AI viết code ngắn nhưng khó hiểu.
* Có nguy cơ làm sai logic chiết khấu ban đầu.
* Không nhấn mạnh việc bảo toàn nghiệp vụ cũ.

Vì vậy, phương án C không tối ưu cho mục tiêu Clean Code trong trường hợp này.

---

## 4. Kết luận

Phương án B là lựa chọn tốt nhất vì có đầy đủ 5 thành phần quan trọng của một prompt hiệu quả: **Vai trò, Mục tiêu, Ngữ cảnh, Ràng buộc và Định dạng**. Prompt này giúp AI tái cấu trúc mã nguồn đúng trọng tâm, sử dụng guard clauses, giữ nguyên logic tính chiết khấu và trình bày kết quả rõ ràng.
