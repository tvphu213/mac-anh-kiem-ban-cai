# Mặc Ảnh Kiếm — bản cài

Game hành động nhập vai võ hiệp 3D, vẽ theo lối thuỷ mặc. Kho này chỉ chứa **file cài** của game, không chứa mã nguồn.

Trang tải: **https://huyenlac3d.vercel.app**

## Tải bản mới nhất

| Máy | File |
|---|---|
| Windows 10/11 (64-bit) | [MacAnhKiem-windows.exe](https://github.com/tvphu213/mac-anh-kiem-ban-cai/releases/latest/download/MacAnhKiem-windows.exe) |
| Android (điện thoại 64-bit) | [MacAnhKiem-android.apk](https://github.com/tvphu213/mac-anh-kiem-ban-cai/releases/latest/download/MacAnhKiem-android.apk) |
| Linux (64-bit) | [MacAnhKiem-linux.tar.gz](https://github.com/tvphu213/mac-anh-kiem-ban-cai/releases/latest/download/MacAnhKiem-linux.tar.gz) |

Các bản trước: xem mục [Releases](https://github.com/tvphu213/mac-anh-kiem-ban-cai/releases).

## Cài thế nào

**Windows.** Tải file `.exe` về rồi mở, không cần cài. Lần đầu Windows có thể hiện bảng xanh "Windows protected your PC" vì game chưa mua chứng chỉ ký: bấm **More info** rồi **Run anyway**.

**Android.** Tải file `.apk`, mở nó trong mục Tải xuống. Điện thoại sẽ hỏi có cho phép cài ứng dụng từ nguồn này không: bật cho trình duyệt rồi bấm Cài đặt. Bản mới cài đè lên bản cũ, không mất tiến trình.

**Linux.** Tải file `.tar.gz`, bấm chuột phải → Giải nén (Extract), rồi bấm đúp vào `MacAnhKiem.x86_64` trong thư mục vừa giải nén. Nếu vẫn không mở: chuột phải vào file → Properties → bật "Executable as Program".

## Kiểm tra file

Mỗi bản phát hành có `SHA256SUMS.txt`. Trên Linux: `sha256sum -c SHA256SUMS.txt`. Trên Windows (PowerShell): `Get-FileHash MacAnhKiem-windows.exe`.

## Nguồn tài nguyên

Game làm bằng Godot Engine (giấy phép MIT). Tài nguyên bên thứ ba ghi trong [CREDITS.md](CREDITS.md).
