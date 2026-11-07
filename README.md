# ShadowFlow Studio — bản dùng thử

Trang này chỉ chứa **bản cài** ShadowFlow Studio cho Windows và macOS để dùng thử. Mã nguồn không nằm ở đây.

## Tải về

Vào [bản mới nhất](https://github.com/tdzard94/ShadowFlowStudio-releases/releases/latest) và tải:

- **Windows (64-bit):** `ShadowFlow-Studio-Setup-<phiên bản>.exe`
- **macOS (Intel và Apple Silicon):** `ShadowFlow-Studio-<phiên bản>-universal.dmg`

## Cài đặt

### Windows

1. Chạy file `.exe` vừa tải.
2. Bản dùng thử chưa được ký số, nên Windows có thể hiện "Windows protected your PC". Bấm **More info**, rồi **Run anyway**.
3. Chọn thư mục cài và hoàn tất.

### macOS

1. Mở file `.dmg` và kéo **ShadowFlow Studio** vào **Applications**.
2. Bản dùng thử chưa được Apple công chứng (notarize). Lần đầu mở: chuột phải vào app trong Applications, chọn **Open**, rồi **Open** lần nữa.
3. Nếu không có nút Open: vào **System Settings → Privacy & Security**, kéo xuống và bấm **Open Anyway**.
4. Nếu macOS báo app "is damaged" (bị hỏng), chạy lệnh sau trong Terminal rồi mở lại:

   ```bash
   xattr -dr com.apple.quarantine "/Applications/ShadowFlow Studio.app"
   ```

## Đăng nhập

Studio cần **API key** của tài khoản zios.tools: lấy key trên web dashboard của zios.tools và dán vào màn hình đăng nhập. Bản dùng thử dùng được tối đa 5 iPhone.

## Cập nhật

- **Windows:** Studio tự tải bản mới và cài khi bạn khởi động lại app.
- **macOS:** Studio báo có bản mới và mở trang tải.

## Góp ý

Gửi lỗi và góp ý cho người đã gửi bạn liên kết này.
