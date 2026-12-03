# Ghi âm ra văn bản (Android, ngoại tuyến)

App chuyển file ghi âm tiếng Việt thành văn bản **ngay trên điện thoại**, không gửi dữ liệu ra ngoài.
Công nghệ nhận dạng: Vosk (mã nguồn mở, Apache 2.0) với mô hình `vosk-model-small-vn-0.4` (~32 MB).

## Tính năng
- Chọn file ghi âm: m4a, mp3, aac, wav, ogg, amr, 3gp, mp4… (dùng bộ giải mã có sẵn của Android).
- Nhận file **chia sẻ** trực tiếp từ Zalo, app Ghi âm, Trình quản lý file: bấm *Chia sẻ → Ghi âm ra văn bản*.
- Hiện văn bản dần dần trong lúc xử lý; có thanh tiến độ và nút **Dừng**.
- Tuỳ chọn chèn mốc thời gian `[phút:giây]` đầu mỗi câu (tiện đối chiếu khi nghe lại).
- Sửa văn bản trực tiếp, rồi **Sao chép / Chia sẻ / Lưu .txt**.
- File dài (họp 1–2 giờ) xử lý được: âm thanh được đọc từng đoạn, không tốn bộ nhớ.

## Cách 1 — Đóng gói APK bằng Android Studio (khoảng 15 phút)
1. Cài Android Studio (bản mới nhất) trên máy tính: https://developer.android.com/studio
2. Giải nén thư mục `GhiAmRaVanBan`, mở Android Studio → **Open** → chọn thư mục đó.
   Lần đầu Android Studio tự tải các thành phần cần thiết (cần mạng, vài phút).
3. Menu **Build → Build App Bundle(s) / APK(s) → Build APK(s)**.
4. File APK nằm ở `app/build/outputs/apk/debug/app-debug.apk`. Gửi file này sang điện thoại
   (Zalo, cáp USB…) rồi mở để cài (cho phép "Cài ứng dụng không rõ nguồn gốc" khi được hỏi).

## Cách 2 — Để GitHub đóng gói tự động (không cần cài gì)
1. Tạo kho (repository) trên GitHub, tải toàn bộ thư mục lên.
2. Vào thẻ **Actions** → chờ "Build APK" chạy xong (~5 phút) → tải mục **GhiAmRaVanBan-apk**.

## Sử dụng
1. Mở app lần đầu → **Tải mô hình (32 MB)** (cần mạng, chỉ 1 lần).
   Nếu máy không có mạng: tải file `vosk-model-small-vn-0.4.zip` tại
   https://alphacephei.com/vosk/models trên máy khác, gửi sang điện thoại, rồi bấm **Nhập từ file .zip**.
2. Bấm **Chọn file ghi âm** (hoặc chia sẻ file từ app khác sang).
3. Chờ xử lý — màn hình được giữ sáng, nên để app mở cho tới khi xong.
   Tốc độ tuỳ cấu hình máy; thường nhanh hơn thời lượng ghi âm.

## Lưu ý về chất lượng
- Mô hình ngoại tuyến cho kết quả **khá** với giọng đọc rõ, ít tạp âm; sai nhiều hơn khi
  nhiều người nói chen nhau, giọng địa phương nặng, thuật ngữ chuyên ngành, hoặc thu xa micro.
- Kết quả không có dấu câu giữa câu; app tự viết hoa đầu câu và thêm dấu chấm cuối mỗi đoạn ngắt hơi.
- Nên rà soát và sửa trước khi dùng làm biên bản chính thức.
- Muốn chính xác hơn có thể nhập mô hình lớn `vosk-model-vn-0.4.zip` (78 MB) bằng nút **Nhập từ file .zip**
  (nút **Đổi mô hình khác (.zip)**) — đổi lại nặng máy và chậm hơn.

## Cấu trúc mã
- `MainActivity.kt` — giao diện, chọn file, nhận file chia sẻ, lưu/chia sẻ kết quả.
- `AudioDecoder.kt` — giải mã âm thanh → PCM 16 kHz mono.
- `Transcriber.kt` — gọi Vosk, định dạng câu, mốc thời gian.
- `ModelManager.kt` — tải / nhập / giải nén mô hình.
