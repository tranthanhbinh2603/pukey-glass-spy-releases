# GlassSpy — bản phát hành

Overlay chỉ đọc cho **PUKEY GODDESS SHOT TRICK** (UE 5.8): hiện tên đồ uống và
"Độ say: N" trên từng ly theo thời gian thực.

Repo này **chỉ chứa file exe**. Mã nguồn nằm trong repo private `pukey-glass-spy`.
Bản build được GitHub Actions tạo tự động từ nhánh `main`.

## Tải về

Link cố định, luôn trỏ về bản mới nhất:

<https://github.com/tranthanhbinh2603/pukey-glass-spy-releases/releases/download/latest/GlassSpy.exe>

Trang release: <https://github.com/tranthanhbinh2603/pukey-glass-spy-releases/releases/latest>

File duy nhất trong release: `GlassSpy.exe` (~0.7 MB, x64, không cần cài thêm gì).

## Dùng

1. Mở game trước.
2. Chạy `GlassSpy.exe` (không hiện cửa sổ console đen).
3. Phím tắt: `F8` ẩn/hiện overlay, `F9` quét lại, `F7` đổi kiểu hiển thị,
   `F3`/`F4` chỉnh độ giãn ngang.
4. `glassspy.ini` (nếu có) nằm cạnh exe, chứa offset và cấu hình cho build
   UE 5.8 CL-58902052.

Overlay không inject, không sửa file game; chỉ đọc bộ nhớ bằng
`ReadProcessMemory` và vẽ bằng GDI trên một cửa sổ layered click-through.
Overlay tự ẩn khi cửa sổ game không phải cửa sổ đang dùng.

## Lưu ý

- Nếu game cập nhật build mới, offset trong `glassspy.ini` có thể phải đo lại;
  khi lệch, tool không đọc được gì và không làm hỏng game.
- File không ký số, Windows SmartScreen có thể hỏi khi chạy lần đầu.
