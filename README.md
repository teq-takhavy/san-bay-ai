# Săn bẫy AI

Game ôn tập 94 câu trắc nghiệm về năng lực sử dụng AI, lấy từ **Sổ ôn AI**. Trả lời đúng để hạ quái; câu sai quay lại cho tới khi nhớ.

**Chơi ngay:** https://teq-takhavy.github.io/san-bay-ai/

## Chế độ chơi

- **Bài học trước trận**: bấm vào một con quái là thấy lộ trình bài học của chủ đề đó. Mỗi thẻ khái niệm gồm: nói ngắn, giải thích, sơ đồ các bước, ví dụ đời thường, mẹo nhớ, cách nhận ra trong đề, bẫy hay gặp, và một câu tự kiểm tra Đúng/Sai phải trả lời mới sang được thẻ tiếp. Học xong có trang "Nhớ lại nhanh" để tự nhắc lại ý chính trước khi lật xem.
- **Ôn khái niệm khi sai**: sau mỗi câu trong trận có nút mở lại thẻ khái niệm liên quan.
- **Sổ khái niệm**: xem lại cả 57 thẻ bất cứ lúc nào từ trang chính.
- **Bản đồ 8 con quái**: mỗi con giữ một chủ đề. Mỗi ván 6 câu, 3 tim. Câu sai bị đưa lại vào ván sau vài câu.
- **Boss Vua Bịa**: 10 câu hay sai hoặc chưa thuộc nhất, 5 tim.
- **Chớp nhoáng 60 giây**: mỗi thẻ là một câu và một phương án, đoán "Đáp án đúng" hay "Bẫy". Sai bị trừ 3 giây.
- **Đoán nguyên tắc**: đọc đề và đáp án, chọn nguyên tắc nào trong 6 nguyên tắc đã ra đáp án đó.

Một câu tính là "thuộc" khi trả lời đúng 2 lần liền. Câu từng sai được ưu tiên hỏi lại.

Phím tắt: A–D hoặc 1–4 để chọn, Enter để sang câu; ← / → (hoặc F / J) trong vòng chớp nhoáng.

## Chạy

Trang tải `data.json` bằng `fetch`, nên cần mở qua một web server, không mở trực tiếp file:

```bash
python3 -m http.server 8000
```

Rồi mở http://localhost:8000.

## Cấu trúc

- `index.html`: toàn bộ giao diện và logic game (HTML, CSS, JS, không cần build).
- `data.json`: 94 câu hỏi. Mỗi câu có `n` (số câu), `lv` (1 cơ bản, 2 trung bình, 3 nâng cao), `tp` (chủ đề), `pr` (nguyên tắc), `q` (đề), `o` (4 phương án), `a` (chỉ số đáp án đúng, hoặc mảng nếu có nhiều đáp án), `w` (vì sao đúng), `t` (bẫy), `note` (ghi chú).

- `lessons.json`: bài học theo chủ đề (khoá `nen`, `mcp`, … và `pr` cho 6 nguyên tắc). Mỗi chủ đề có `intro` và `cards`; mỗi thẻ có `id`, `t` (tên), `s` (nói ngắn), `d` (giải thích), `flow` (các bước, tuỳ chọn), `ex` (ví dụ đời thường), `m` (mẹo nhớ, tuỳ chọn), `sign` (nhận ra trong đề), `trap` (bẫy), `chk` (câu tự kiểm tra: `s`, `a` đúng/sai, `w` giải thích), `qs` (các câu hỏi dùng khái niệm này).

Tiến độ lưu trong `localStorage` của trình duyệt (khoá `san-bay-ai-v1`).

## Lưu ý

Đáp án do Claude soạn, không phải đáp án chính thức của người ra đề. Câu 41 có thể có hai đáp án hợp lý (B và D), game chấm đúng cả hai.
