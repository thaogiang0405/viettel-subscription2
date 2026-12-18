# Viettel Subscription

Hệ thống web tra cứu, đăng ký và quản lý gói cước viễn thông Viettel, được phát triển bằng Laravel. Dự án mô phỏng quy trình đăng ký gói cước và xử lý yêu cầu của khách hàng trên một nền tảng quản trị tập trung.

![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4?logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20?logo=laravel&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql&logoColor=white)
![Blade](https://img.shields.io/badge/Blade-Templates-FF2D20?logo=laravel&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)

## Mục lục

- [Giới thiệu](#giới-thiệu)
- [Chức năng](#chức-năng)
- [Công nghệ sử dụng](#công-nghệ-sử-dụng)
- [Kiến trúc và cấu trúc thư mục](#kiến-trúc-và-cấu-trúc-thư-mục)
- [Cơ sở dữ liệu](#cơ-sở-dữ-liệu)
- [Hướng dẫn cài đặt](#hướng-dẫn-cài-đặt)
- [Các trang chính](#các-trang-chính)
- [Kiểm thử](#kiểm-thử)
- [Tình trạng và hướng phát triển](#tình-trạng-và-hướng-phát-triển)

## Giới thiệu

Viettel Subscription hỗ trợ khách hàng tìm kiếm gói cước theo nhu cầu sử dụng, xem thông tin dung lượng, giá cước, chu kỳ và ưu đãi, sau đó gửi yêu cầu đăng ký. Quản trị viên có thể quản lý danh mục gói cước, theo dõi yêu cầu đăng ký và tổng hợp số liệu thông qua dashboard.

**Mục tiêu của dự án:**

- Đơn giản hóa việc tra cứu và lựa chọn gói cước 4G/5G.
- Tổ chức quy trình tiếp nhận và xử lý yêu cầu đăng ký.
- Hỗ trợ quản lý dữ liệu gói cước, SIM và yêu cầu của khách hàng.
- Cung cấp số liệu thống kê phục vụ công tác quản trị.

## Chức năng

### Khách hàng (User)

| Chức năng | Mô tả |
| --- | --- |
| Đăng ký tài khoản | Nhập thông tin cá nhân và xác nhận mã OTP 6 chữ số qua email. |
| Đăng nhập / đăng xuất | Truy cập hệ thống bằng tài khoản đã đăng ký. |
| Tra cứu gói cước | Xem gói trả trước, trả sau, gói data và combo. |
| Tìm kiếm và phân loại | Tìm gói cước theo tên và xem danh sách theo loại hoặc chu kỳ. |
| Chi tiết gói cước | Xem giá, dung lượng, chu kỳ và các ưu đãi của gói. |
| Đăng ký gói cước | Gửi thông tin đăng ký để quản trị viên tiếp nhận và xử lý. |
| Chọn SIM | Lựa chọn số SIM trong danh sách số hiện có theo luồng đăng ký. |
| Thông tin hỗ trợ | Xem trang giới thiệu, câu hỏi thường gặp và chất lượng dịch vụ. |

### Quản trị viên (Admin)

| Chức năng | Mô tả |
| --- | --- |
| Dashboard | Tổng hợp số người dùng, lượt đăng ký, yêu cầu chờ xử lý và doanh thu tính từ yêu cầu hoàn thành. |
| Quản lý gói cước | Xem, tìm kiếm, thêm, chỉnh sửa và xóa gói cước. |
| Quản lý đăng ký | Theo dõi danh sách đăng ký trả trước có SIM, không có SIM và đăng ký trả sau. |
| Xử lý yêu cầu | Cập nhật thông tin xử lý và trạng thái đăng ký. |
| Xuất báo cáo | Xuất dữ liệu danh mục gói cước và số liệu thống kê dưới định dạng CSV. |

### Luồng nghiệp vụ chính

```mermaid
flowchart LR
    A["Khách hàng"] --> B["Tra cứu gói cước"]
    B --> C["Xem chi tiết"]
    C --> D["Gửi yêu cầu đăng ký"]
    D --> E["Lưu yêu cầu vào hệ thống"]
    E --> F["Quản trị viên xử lý"]
    F --> G["Cập nhật trạng thái"]
    G --> H["Tổng hợp thống kê"]
```

## Công nghệ sử dụng

| Thành phần | Công nghệ |
| --- | --- |
| Backend | PHP 8.2+, Laravel 12 |
| Frontend | Blade, HTML, CSS, JavaScript |
| Công cụ frontend | Vite 6, Tailwind CSS 4, Axios |
| Cơ sở dữ liệu | MySQL (khuyến nghị), Eloquent ORM, Query Builder |
| Xác thực | Laravel Authentication, Session và Hash |
| Gửi email | Laravel Mail, OTP qua email |
| Quản lý thư viện | Composer, npm |
| Kiểm thử | PHPUnit 11 |
| Cấu hình triển khai | Dockerfile, render.yaml |

## Kiến trúc và cấu trúc thư mục

Dự án tổ chức theo mô hình **MVC (Model – View – Controller)** của Laravel.

```mermaid
flowchart TD
    A["Trình duyệt"] --> B["Laravel Routes"]
    B --> C["Controllers"]
    C --> D["Eloquent / Query Builder"]
    D --> E[("MySQL")]
    C --> F["Blade Views"]
    F --> A
    C --> G["Laravel Mail / OTP"]
```

```text
viettel-subscription/
├── app/
│   ├── Http/Controllers/    # Xử lý yêu cầu và nghiệp vụ
│   ├── Mail/                # Email OTP
│   └── Models/              # Các model dữ liệu
├── config/                  # Cấu hình Laravel
├── database/
│   ├── migrations/          # Cấu trúc bảng dữ liệu
│   ├── factories/           # Tạo dữ liệu kiểm thử
│   └── seeders/             # Khởi tạo dữ liệu
├── public/                  # Tài nguyên tĩnh và entry point
├── resources/
│   ├── views/
│   │   ├── admin/           # Giao diện quản trị
│   │   ├── auth/            # Giao diện khách hàng
│   │   └── emails/          # Mẫu email
│   ├── css/
│   └── js/
├── routes/web.php           # Định nghĩa web routes
├── tests/                   # Unit và Feature tests
├── .env.example             # Mẫu biến môi trường
├── composer.json
├── package.json
├── Dockerfile
└── render.yaml
```

## Cơ sở dữ liệu

Các bảng nghiệp vụ được định nghĩa trong thư mục [database/migrations](database/migrations):

| Bảng | Vai trò |
| --- | --- |
| `users` | Lưu tài khoản và vai trò người dùng. |
| `goi_cuoc` | Lưu danh mục, giá cước, dung lượng và chu kỳ của gói. |
| `goi_combo_chi_tiet` | Lưu thông tin ưu đãi bổ sung của gói combo. |
| `goi_tra_sau` | Lưu thông tin gói cước trả sau. |
| `vung_zone` | Lưu thông tin dung lượng và phạm vi áp dụng theo vùng. |
| `user_package` | Lưu thông tin và trạng thái yêu cầu đăng ký. |
| `sim` | Lưu danh sách SIM và trạng thái lựa chọn số. |

Ngoài ra, mã nguồn còn có bảng `packages` từ phiên bản gói cước trước đó và các bảng phục vụ Laravel như session, cache và jobs.

## Hướng dẫn cài đặt

### 1. Yêu cầu môi trường

- PHP 8.2 trở lên, có các extension Laravel cần thiết và `pdo_mysql`.
- Composer 2.
- Node.js 20 trở lên và npm.
- MySQL đang hoạt động.
- Git.

### 2. Tải mã nguồn và cài thư viện

```bash
git clone https://github.com/thaogiang0405/viettel-subscription.git
cd viettel-subscription
composer install
npm install
```

### 3. Thiết lập biến môi trường

Sao chép `.env.example` thành `.env`.

**Windows (PowerShell):**

```powershell
Copy-Item .env.example .env
```

**macOS / Linux:**

```bash
cp .env.example .env
```

Tạo application key:

```bash
php artisan key:generate
```

### 4. Cấu hình MySQL

Tạo một cơ sở dữ liệu trống dành riêng cho môi trường phát triển, ví dụ `viettel_subscription`. Sau đó cập nhật các biến trong file `.env`:

```dotenv
APP_NAME="Viettel Subscription"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=viettel_subscription
DB_USERNAME=your_db_username
DB_PASSWORD=your_db_password
```

> **Lưu ý về cơ sở dữ liệu:** File mẫu mặc định sử dụng SQLite, nhưng dashboard hiện có các truy vấn dành cho MySQL (ví dụ `MONTH(...)`), vì vậy nên dùng MySQL để phát triển. Một số migration hiện chưa đồng nhất về thứ tự tạo bảng, tên cột và khóa ngoại; cần rà soát trước khi khởi tạo một cơ sở dữ liệu hoàn toàn mới.

Sau khi cấu hình và kiểm tra các migration phù hợp với schema:

```bash
php artisan config:clear
php artisan migrate
```

Seeder hiện chỉ là seeder mẫu; repository chưa cung cấp đầy đủ dữ liệu mẫu về gói cước, SIM hoặc tài khoản quản trị. Cần chuẩn bị dữ liệu thử nghiệm tương ứng khi demo. Không chạy lệnh xóa hoặc khởi tạo lại bảng trên cơ sở dữ liệu đang chứa dữ liệu quan trọng.

### 5. Cấu hình email OTP

Để kiểm tra luồng đăng ký trên máy local mà không gửi email thật, có thể giữ cấu hình:

```dotenv
MAIL_MAILER=log
```

Email OTP được ghi vào log Laravel, thông thường tại `storage/logs/laravel.log`.

Để gửi email thật, cấu hình SMTP theo nhà cung cấp email:

```dotenv
MAIL_MAILER=smtp
MAIL_HOST=your_smtp_host
MAIL_PORT=587
MAIL_USERNAME=your_smtp_username
MAIL_PASSWORD=your_smtp_password
MAIL_FROM_ADDRESS=your_email@example.com
MAIL_FROM_NAME="Viettel Subscription"
```

> Không commit file `.env`, mật khẩu cơ sở dữ liệu, thông tin SMTP hoặc dữ liệu cá nhân thật lên GitHub.

### 6. Khởi động dự án

Chạy Laravel ở terminal thứ nhất:

```bash
php artisan serve
```

Chạy Vite ở terminal thứ hai:

```bash
npm run dev
```

Truy cập **http://127.0.0.1:8000** trên trình duyệt.

Có thể build tài nguyên frontend bằng lệnh:

```bash
npm run build
```

Repository cũng có `Dockerfile` và `render.yaml` phục vụ việc cấu hình triển khai. Các cấu hình này cần được kiểm tra và hoàn thiện theo môi trường thực tế trước khi sử dụng.

## Các trang chính

| Đường dẫn | Chức năng |
| --- | --- |
| `/` | Trang chủ và danh sách gói cước. |
| `/register` | Đăng ký tài khoản. |
| `/login` | Đăng nhập. |
| `/otp` | Xác nhận OTP. |
| `/goi-tra-truoc` | Danh sách gói trả trước. |
| `/goi-tra-sau` | Danh sách gói trả sau. |
| `/onlydata` | Danh sách gói data. |
| `/combo` | Danh sách gói combo. |
| `/goi/{id}` | Chi tiết gói cước. |
| `/chon-so/{id}` | Chọn số SIM. |
| `/adminIndex` | Dashboard quản trị. |
| `/goi_cuoc` | Quản lý danh mục gói cước. |

## Kiểm thử

Chạy các bài kiểm thử có trong repository:

```bash
php artisan test
```

Xem danh sách route:

```bash
php artisan route:list
```

Thư mục `tests/` hiện có các bài kiểm thử mẫu của Laravel. Cần bổ sung test nghiệp vụ cho luồng đăng ký OTP, tra cứu gói cước, chọn SIM, cập nhật trạng thái và quản trị.

## Tình trạng và hướng phát triển

Dự án hiện là ứng dụng mô phỏng nghiệp vụ đăng ký gói cước, chưa xác nhận tích hợp trực tiếp với hệ thống kích hoạt dịch vụ của nhà mạng.

Các hạng mục cần tiếp tục hoàn thiện:

- Đồng bộ migration và bổ sung dữ liệu mẫu để có thể cài đặt từ đầu.
- Hoàn thiện chức năng lịch sử đăng ký, hủy gói và luồng thanh toán.
- Rà soát phân quyền quản trị, bảo mật OTP và bảo vệ dữ liệu người dùng.
- Bổ sung kiểm thử tự động cho các luồng nghiệp vụ quan trọng.
- Kiểm tra cấu hình build và triển khai ứng dụng.

Số liệu doanh thu trên dashboard được tổng hợp từ dữ liệu đăng ký trong hệ thống, không phải số liệu xác nhận giao dịch thanh toán thực tế.

---

**Viettel Subscription** — Laravel web application for telecom package management.

Tên Viettel được sử dụng để mô tả phạm vi nghiệp vụ của dự án; repository không được xác nhận là sản phẩm hoặc dịch vụ chính thức của Viettel.
