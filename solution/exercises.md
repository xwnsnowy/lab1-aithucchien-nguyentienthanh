# Ngày 1 — Bài Tập & Phản Ánh

## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:

```bash
python template.py
```

Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature

Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)

> Qua bốn phản hồi, tôi nhận thấy khi temperature tăng dần (từ 0.0 đến 1.5), AI có xu hướng chọn những sự thật ít phổ biến hơn và cách diễn đạt trở nên chi tiết, đa dạng hơn. Ở mức 0.0 và 0.5, AI tập trung vào các chủ đề quen thuộc (di sản, ẩm thực), trong khi ở mức 1.0 và 1.5, AI bắt đầu đưa ra các thông tin mang tính chuyên biệt hơn (54 dân tộc, thông số kỹ thuật đường sắt 1.000mm) với cấu trúc câu dài và mang tính mô tả cao hơn.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**

> Tôi sẽ đặt temperature ở mức thấp, khoảng 0.0 đến 0.2.
> Lý do: Trong hỗ trợ khách hàng, yêu cầu quan trọng nhất là tính nhất quán (consistency) và sự chính xác (accuracy). Việc để temperature thấp giúp chatbot luôn đưa ra một câu trả lời đồng nhất cho cùng một vấn đề kỹ thuật hoặc chính sách, đồng thời giảm thiểu tối đa tình trạng "ảo giác" (hallucination) - tránh việc AI tự ý sáng tạo ra các thông tin không có thực gây hiểu lầm cho khách hàng.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí

Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**

> Dựa trên bảng giá: GPT-4o ($0.010/1K tokens) và GPT-4o-mini ($0.0006/1K tokens).
Ta có tỉ lệ: $0.010 / 0.0006 \approx 16.67$.
> Vậy với cùng một workload (10.000 người dùng x 3 lần gọi x 350 tokens), chi phí sử dụng GPT-4o sẽ đắt hơn GPT-4o-mini khoảng 16.7 lần.
> (Cụ thể: GPT-4o tốn khoảng $105/ngày, trong khi GPT-4o-mini chỉ tốn khoảng $6.3/ngày).

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**

> Trường hợp GPT-4o xứng đáng: Khi cần thực hiện các tác vụ logic phức tạp như Review mã nguồn (Code Review), phân tích dữ liệu chuyên sâu hoặc giải quyết các bài toán yêu cầu suy luận đa bước. Ở đây, độ chính xác cao của GPT-4o giúp giảm thiểu sai sót nghiêm trọng mà các model nhỏ hơn dễ mắc phải.

Trường hợp GPT-4o-mini tốt hơn: Khi xây dựng các tính năng có tần suất sử dụng cao nhưng yêu cầu logic đơn giản như Phân loại cảm xúc (Sentiment Analysis), tóm tắt đoạn văn ngắn, hoặc làm chatbot trả lời các câu hỏi thường gặp (FAQs). GPT-4o-mini giúp tối ưu hóa chi phí vận hành và mang lại tốc độ phản hồi (latency) cực nhanh cho trải nghiệm người dùng.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming

**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)

> Streaming quan trọng nhất trong các ứng dụng đối thoại trực tiếp (Chatbot, Virtual Assistant) hoặc khi cần sinh các đoạn văn bản dài, vì nó giúp giảm "thời gian chờ phản hồi đầu tiên" (Time to First Token), tạo cảm giác AI đang "suy nghĩ" và phản hồi ngay lập tức, từ đó cải thiện đáng kể trải nghiệm người dùng (UX). Ngược lại, non-streaming lại phù hợp hơn trong các tác vụ xử lý ngầm (Background Jobs) như: trích xuất dữ liệu có cấu trúc (JSON), phân tích cú pháp mã nguồn, hoặc khi kết quả đầu ra cần được một hàm khác xử lý trọn vẹn trước khi hiển thị (ví dụ: gửi email tự động hoặc cập nhật cơ sở dữ liệu).

## Danh Sách Kiểm Tra Nộp Bài

- [ ] Tất cả tests pass: `pytest tests/ -v`
- [ ] `call_openai` đã triển khai và kiểm thử
- [ ] `call_openai_mini` đã triển khai và kiểm thử
- [ ] `compare_models` đã triển khai và kiểm thử
- [ ] `streaming_chatbot` đã triển khai và kiểm thử
- [ ] `retry_with_backoff` đã triển khai và kiểm thử
- [ ] `batch_compare` đã triển khai và kiểm thử
- [ ] `format_comparison_table` đã triển khai và kiểm thử
- [ ] `exercises.md` đã điền đầy đủ
- [ ] Sao chép bài làm vào folder `solution` và đặt tên theo quy định
