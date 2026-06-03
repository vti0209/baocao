# CHƯƠNG 4: TRIỂN KHAI THỰC HIỆN DỰ ÁN (IMPLEMENTATION)

Chương này trình bày chi tiết quá trình hiện thực hóa kỹ thuật và triển khai mã nguồn của Nền tảng Sự kiện Cộng đồng **EventHub**. Nhóm phát triển đã áp dụng kiến trúc full-stack hiện đại, phân tách hoàn toàn thành **3 kho lưu trữ (repositories) độc lập**: phía máy chủ sử dụng **Laravel 12 (PHP 8.2)**, hai ứng dụng giao diện người dùng sử dụng **React 19 + Vite**, và hệ quản trị cơ sở dữ liệu **MySQL**. Cách tổ chức này đảm bảo tính phân tách trách nhiệm, dễ mở rộng và dễ bảo trì cho từng thành phần của hệ thống.

---

## 4.1 Cấu trúc mã nguồn Front-End (Front-End Structure)

Hệ thống giao diện người dùng của EventHub được tách thành **2 ứng dụng React độc lập**, mỗi ứng dụng phục vụ một nhóm người dùng khác nhau. Cách tiếp cận này giúp tối ưu hóa kích thước bundle, tăng cường bảo mật theo vai trò và cá nhân hóa trải nghiệm cho từng đối tượng.

---

### 4.1.1 Ứng dụng dành cho Người tham dự — `attendee-client`

Kho lưu trữ này phục vụ người dân và người tham gia sự kiện. Giao diện được tối ưu hóa cho tốc độ tải trang, khả năng khám phá sự kiện và quy trình đăng ký trực quan. Mã nguồn tổ chức theo kiến trúc hướng thành phần (Component-based Architecture):

```
attendee-client/
├── index.html                  # Entry point HTML duy nhất của ứng dụng SPA
├── vite.config.js              # Cấu hình bundler Vite (proxy, alias, build)
├── tailwind.config.js          # Cấu hình hệ thống thiết kế Tailwind CSS
├── eslint.config.js            # Quy tắc kiểm tra chất lượng mã nguồn
├── package.json                # Khai báo dependencies và các lệnh npm
└── src/
    ├── main.jsx                # Điểm khởi tạo — mount React vào DOM
    ├── App.jsx                 # Cấu hình tuyến đường (routing) chính của ứng dụng
    ├── App.css                 # CSS toàn cục cho ứng dụng
    ├── index.css               # CSS gốc, biến màu sắc và font chữ toàn cục
    ├── assets/                 # Tài nguyên tĩnh (logo, hình ảnh mẫu)
    ├── store/
    │   └── authStore.js        # Quản lý trạng thái xác thực toàn cục bằng Zustand
    ├── hooks/
    │   └── useAuth.js          # Custom Hook đóng gói logic kiểm tra đăng nhập
    ├── services/
    │   └── api.js              # Khởi tạo Axios instance, tập trung hóa gọi API
    ├── components/
    │   ├── home/
    │   │   ├── EventCard.jsx       # Card hiển thị tóm tắt thông tin một sự kiện
    │   │   ├── CategoryCard.jsx    # Card hiển thị danh mục sự kiện
    │   │   ├── SearchBar.jsx       # Thanh tìm kiếm sự kiện theo từ khóa
    │   │   └── style/              # CSS riêng cho các thành phần trang chủ
    │   ├── layout/
    │   │   ├── Header.jsx          # Thanh điều hướng trên cùng (Navbar)
    │   │   └── Footer.jsx          # Chân trang
    │   ├── registration/
    │   │   ├── FreeRegistrationForm.jsx   # Biểu mẫu đăng ký sự kiện miễn phí (hỗ trợ form động)
    │   │   ├── PaidRegistrationForm.jsx   # Biểu mẫu đăng ký sự kiện trả phí + tích hợp VNPay
    │   │   └── RegistrationForm.css       # CSS cho khu vực biểu mẫu đăng ký
    │   ├── reviews/
    │   │   └── ReviewSubmissionForm.jsx   # Biểu mẫu gửi đánh giá sau khi sự kiện kết thúc
    │   └── toast/
    │       └── Toast.jsx              # Hệ thống thông báo trạng thái nổi (toast notification)
    └── pages/
        ├── Home.jsx             # Trang chủ — hiển thị sự kiện nổi bật và tìm kiếm
        ├── Event.jsx            # Trang danh sách tất cả sự kiện với bộ lọc
        ├── EventDetail.jsx      # Trang chi tiết sự kiện + cổng đăng ký tham gia
        ├── Profile.jsx          # Trang hồ sơ cá nhân và lịch sử vé tham dự
        ├── Login.jsx            # Trang đăng nhập tài khoản người tham dự
        ├── Register.jsx         # Trang tạo tài khoản mới
        ├── OAuthSuccess.jsx     # Nhận và xử lý token sau khi đăng nhập qua Google OAuth
        ├── NotificationPage.jsx # Trang xem thông báo hệ thống
        ├── About.jsx            # Trang giới thiệu nền tảng
        ├── Contact.jsx          # Trang liên hệ
        └── style/               # CSS riêng cho từng trang
```

> **Hình 4.1:** *(Chụp màn hình — xem hướng dẫn bên dưới)* Cấu trúc thư mục `attendee-client` hiển thị trong VS Code Explorer, cho thấy sự phân chia rõ ràng giữa `components/`, `pages/`, `hooks/`, `store/` và `services/`.

**Hướng dẫn chụp ảnh Hình 4.1:**
> Mở VS Code → mở folder `attendee-client` → bấm vào biểu tượng Explorer bên trái → mở rộng cây thư mục `src/` → chụp lại toàn bộ cây thư mục, đảm bảo thấy rõ các folder `components`, `pages`, `hooks`, `store`, `services`.

---

### 4.1.2 Ứng dụng dành cho Ban Tổ chức — `organizer-dashboard`

Kho lưu trữ này là hệ thống quản trị nội bộ dành riêng cho Nhà tổ chức sự kiện. Giao diện được thiết kế ưu tiên độ chính xác dữ liệu, biểu đồ thống kê và các thao tác CRUD phức tạp:

```
organizer-dashboard/
├── index.html                  # Entry point HTML của ứng dụng quản trị
├── vite.config.js              # Cấu hình Vite cho môi trường phát triển và build
├── eslint.config.js            # Cấu hình ESLint kiểm tra chất lượng mã
├── package.json                # Khai báo thư viện và lệnh npm
├── docs/                       # Tài liệu nội bộ của repo
└── src/
    ├── main.jsx                # Điểm khởi tạo — mount React vào DOM
    ├── App.jsx                 # Cấu hình tuyến đường và bảo vệ route (auth guard)
    ├── assets/                 # Tài nguyên tĩnh (logo, biểu tượng)
    ├── services/
    │   └── api.js              # Axios instance cấu hình riêng cho endpoint bảo mật của Organizer
    └── components/
        ├── AuthModal.jsx       # Modal xác thực tích hợp (đăng nhập) cho Nhà tổ chức
        ├── Toast.jsx           # Bộ phát thông báo phản hồi thao tác quản trị
        ├── css/                # CSS toàn cục cho dashboard
        ├── layout/
        │   ├── Navbar.jsx          # Thanh điều hướng trên cùng của dashboard
        │   └── Sidebar.jsx         # Thanh bên điều hướng các module quản trị
        └── pages/
            ├── Hero.jsx            # Trang landing page giới thiệu
            ├── About.jsx           # Trang giới thiệu nền tảng (cho organizer)
            ├── Events.jsx          # Trang quản lý sự kiện tổng hợp (danh sách lớn)
            ├── Dashboard/
            │   ├── Dashboard.jsx       # Bảng số liệu tổng quan với biểu đồ thống kê
            │   ├── CategoryTable.jsx   # Bảng quản lý danh mục sự kiện
            │   ├── CategoryModal.jsx   # Modal thêm/sửa danh mục
            │   └── DeleteConfirmModal.jsx  # Modal xác nhận xóa dữ liệu
            ├── events/
            │   ├── Events.jsx          # Module CRUD sự kiện đầy đủ
            │   ├── EventModal.jsx      # Modal tạo/chỉnh sửa sự kiện
            │   ├── CustomFormManager.jsx # Trình quản lý biểu mẫu tùy chỉnh động
            │   ├── ViewEventModal.jsx  # Modal xem chi tiết sự kiện
            │   ├── ReviewModal.jsx     # Modal xem đánh giá của người tham dự
            │   └── DeleteConfirmModal.jsx  # Modal xác nhận xóa sự kiện
            └── Participants/
                ├── Participants.jsx        # Quản lý danh sách người tham gia
                └── FormResponseModal.jsx   # Modal xem câu trả lời biểu mẫu tùy chỉnh
```

> **Hình 4.2:** *(Chụp màn hình — xem hướng dẫn bên dưới)* Cấu trúc thư mục `organizer-dashboard` trong VS Code Explorer, đặc biệt chú ý cấu trúc lồng nhau của `components/pages/` với 3 module chính: `Dashboard/`, `events/`, và `Participants/`.

**Hướng dẫn chụp ảnh Hình 4.2:**
> Mở VS Code → mở folder `organizer-dashboard` → mở rộng cây `src/components/pages/` → chụp lại toàn bộ, đảm bảo thấy rõ 3 sub-folder `Dashboard`, `events`, `Participants` cùng các file bên trong.

---

## 4.2 Cấu trúc mã nguồn Back-End (Back-End Structure)

Phần máy chủ của EventHub được xây dựng bằng **Laravel 12** — framework PHP hiện đại theo mô hình MVC, với RESTful API cung cấp dữ liệu cho cả 2 ứng dụng giao diện. Nhóm áp dụng nguyên tắc phân tách trách nhiệm rõ ràng, với các tầng Controller, Model và Mail tách biệt nhau hoàn toàn.

```
community-event-api/
├── artisan                     # CLI tool của Laravel để chạy lệnh quản trị hệ thống
├── composer.json               # Khai báo dependencies PHP (Laravel, Sanctum, v.v.)
├── vite.config.js              # Cấu hình Vite cho asset management phía server
├── .env                        # Biến môi trường bảo mật (DB, Mail, VNPay, Google OAuth)
├── Community Event Platform.postman_collection.json  # Bộ test API với Postman
├── app/
│   ├── Http/
│   │   └── Controllers/        # Tầng xử lý logic nghiệp vụ và điều hướng HTTP
│   │       ├── Controller.php              # Controller gốc (base class)
│   │       ├── AuthController.php          # Đăng ký, đăng nhập, đăng xuất (Sanctum)
│   │       ├── GoogleController.php        # Xử lý luồng xác thực Google OAuth2
│   │       ├── EventController.php         # CRUD sự kiện, tìm kiếm, lọc, đánh giá
│   │       ├── CategoryController.php      # CRUD danh mục sự kiện
│   │       ├── RegistrationController.php  # Đăng ký, hủy, duyệt, từ chối, hàng đợi
│   │       ├── PaymentController.php       # Khởi tạo giao dịch VNPay, IPN, Return URL
│   │       └── DashboardController.php     # Thống kê tổng quan cho Dashboard Organizer
│   ├── Mail/                   # Tầng tạo và gửi email tự động
│   │   ├── RegistrationApproved.php        # Email thông báo đăng ký được duyệt
│   │   └── RegistrationRejected.php        # Email thông báo đăng ký bị từ chối
│   ├── Models/                 # Tầng tương tác cơ sở dữ liệu qua Eloquent ORM
│   │   ├── User.php            # Người dùng (hỗ trợ SoftDeletes, phân quyền role)
│   │   ├── Event.php           # Sự kiện (giá, phí, trạng thái, form tùy chỉnh)
│   │   ├── Registration.php    # Đăng ký tham dự (waitlist, additional_info)
│   │   ├── Payment.php         # Giao dịch thanh toán (trạng thái, mã VNPay)
│   │   ├── Category.php        # Danh mục sự kiện
│   │   ├── Review.php          # Đánh giá/nhận xét sự kiện
│   │   ├── FormResponse.php    # Câu trả lời biểu mẫu tùy chỉnh
│   │   └── Notification.php    # Thông báo hệ thống gửi đến người dùng
│   └── Providers/              # Service Providers của Laravel (boot ứng dụng)
├── config/                     # Cấu hình hệ thống (cors.php, sanctum.php, mail.php, v.v.)
├── database/
│   ├── migrations/             # 22 file migration quản lý phiên bản schema CSDL
│   │   ├── 0001_01_01_000000_create_users_table.php
│   │   ├── 2024_05_06_000000_create_events_table.php
│   │   ├── 2026_05_15_000001_create_registrations_table.php
│   │   ├── 2026_05_15_000002_create_reviews_table.php
│   │   ├── 2026_05_20_000001_create_form_responses_table.php
│   │   ├── 2026_05_27_000000_create_payments_table.php
│   │   └── ... (tổng cộng 22 migration)
│   ├── seeders/                # Khởi tạo dữ liệu mẫu phục vụ kiểm thử
│   └── factories/              # Factory sinh dữ liệu giả tự động
├── routes/
│   ├── api.php                 # Bản đồ định tuyến API tập trung toàn hệ thống
│   ├── web.php                 # Tuyến đường web (Google OAuth callback)
│   └── console.php             # Lệnh Artisan tùy chỉnh
├── resources/                  # View Blade (email templates)
├── storage/                    # Thư mục lưu trữ file upload (ảnh sự kiện, ảnh đại diện)
└── tests/                      # Unit test và Feature test của Laravel
```

### Cơ chế xác thực và phân quyền

Hệ thống xác thực được bảo vệ bằng **Laravel Sanctum**. Khi người dùng đăng nhập thành công, máy chủ cấp phát một `personal_access_token`. Token này được Front-End lưu trữ và đính kèm vào header `Authorization: Bearer <token>` trong mọi yêu cầu HTTP tiếp theo. Middleware `auth:sanctum` được bọc quanh các nhóm route bảo mật trong `api.php` để xác thực danh tính và phân quyền (role-based: `attendee` hoặc `organizer`) trước khi yêu cầu chạm đến tầng Controller.

### Bản đồ tuyến đường API (`routes/api.php`)

| Nhóm | Phương thức | Endpoint | Chức năng |
|------|-------------|----------|-----------|
| **Public** | GET | `/api/events` | Lấy danh sách sự kiện đã công bố |
| **Public** | GET | `/api/events/{id}` | Lấy chi tiết một sự kiện |
| **Public** | GET | `/api/events/search` | Tìm kiếm sự kiện theo từ khóa |
| **Public** | POST | `/api/login` | Đăng nhập lấy token Sanctum |
| **Protected** | POST | `/api/events` | Tạo sự kiện mới (chỉ organizer) |
| **Protected** | POST | `/api/events/{id}/register` | Đăng ký tham dự sự kiện miễn phí |
| **Protected** | POST | `/api/events/{id}/register/paid` | Khởi tạo thanh toán VNPay |
| **Protected** | PATCH | `/api/registrations/{id}/approve` | Duyệt đăng ký (chỉ organizer) |
| **Protected** | PATCH | `/api/registrations/{id}/cancel` | Hủy đăng ký (người tham dự) |
| **Public** | GET | `/api/payment/vnpay/return` | Nhận kết quả thanh toán từ VNPay |

> **Hình 4.3:** *(Chụp màn hình — xem hướng dẫn bên dưới)* Cấu trúc thư mục `community-event-api` trong VS Code, hiển thị rõ các thư mục `app/Http/Controllers/`, `app/Models/`, `app/Mail/`, `database/migrations/`, và `routes/`.

**Hướng dẫn chụp ảnh Hình 4.3:**
> Mở VS Code → mở folder `community-event-api` → mở rộng cây `app/` → chụp lại để thấy rõ `Http/Controllers/` (8 file controller), `Models/` (8 model), `Mail/` (2 class). Có thể chụp thêm ảnh `database/migrations/` để minh họa 22 file migration.

---

## 4.3 Hiện thực hóa các Tính năng Cốt lõi (Key Feature Implementation)

### 4.3.1 Tính năng Quản lý Sự kiện và Biểu mẫu Tùy chỉnh — Dành cho Ban Tổ chức (Admin Feature)

#### Mô tả chức năng từ góc nhìn người dùng

Nhà tổ chức (Organizer) đăng nhập vào `organizer-dashboard` và có thể thực hiện đầy đủ vòng đời quản lý sự kiện:

1. **Tạo sự kiện mới**: Nhấn nút "Create Event" → điền thông tin (tên, mô tả, địa điểm, thời gian, sức chứa, giá vé, hình ảnh, danh mục).
2. **Thiết lập biểu mẫu tùy chỉnh**: Trong phần "Registration Requirements", chọn "Require Custom Form" để bật tính năng. Nhà tổ chức có thể thêm các trường thu thập thông tin bổ sung từ người tham dự (ví dụ: "Lý do tham gia", "Chế độ ăn uống", "Số áo") với 3 loại input: Text, Number, Checkbox.
3. **Công bố sự kiện**: Chọn trạng thái `published` để sự kiện xuất hiện trên trang `attendee-client`.
4. **Theo dõi và quản lý**: Xem danh sách người đăng ký, duyệt hoặc từ chối từng đơn đăng ký.

> **Hình 4.4:** *(Chụp màn hình — xem hướng dẫn bên dưới)* Giao diện modal tạo sự kiện trên `organizer-dashboard`, hiển thị đầy đủ form nhập thông tin và khu vực "Custom Form Manager" ở phía dưới.

**Hướng dẫn chụp ảnh Hình 4.4:**
> Mở ứng dụng `organizer-dashboard` trên trình duyệt → đăng nhập tài khoản organizer → vào trang "Events" → nhấn nút "Create Event" → modal tạo sự kiện hiện ra → chụp lại toàn bộ modal, đặc biệt phần "Registration Requirements" phía dưới. Nếu cần, cuộn xuống để thấy khu vực Custom Form Manager.

#### Đoạn mã cốt lõi — Frontend: `CustomFormManager.jsx`

File: `organizer-dashboard/src/components/pages/events/CustomFormManager.jsx`

```jsx
import { useState, useEffect } from 'react';

/**
 * CustomFormManager — Cho phép Nhà tổ chức xây dựng biểu mẫu tùy chỉnh
 * để thu thập thông tin bổ sung từ người tham dự khi đăng ký sự kiện.
 * Dữ liệu cấu trúc form (custom_form_spec) sẽ được lưu dạng JSON vào DB.
 */
const CustomFormManager = ({
  initialFields = [],           // Danh sách trường đã có (khi chỉnh sửa sự kiện)
  requireAdditionalInfo,        // Trạng thái bật/tắt yêu cầu form bổ sung
  onRequireAdditionalInfoChange,// Callback cập nhật trạng thái lên component cha
  onFieldsChange,               // Callback đồng bộ danh sách trường lên component cha
}) => {
  const [fields, setFields] = useState(Array.isArray(initialFields) ? initialFields : []);
  const [newFieldName, setNewFieldName] = useState('');
  const [newFieldType, setNewFieldType] = useState('text'); // text | number | checkbox
  const [newFieldOptions, setNewFieldOptions] = useState([]);
  const [newOptionText, setNewOptionText] = useState('');

  // Mỗi khi danh sách trường thay đổi, đồng bộ lên EventModal để gửi lên API
  useEffect(() => {
    if (typeof onFieldsChange === 'function') {
      onFieldsChange(fields);
    }
  }, [fields, onFieldsChange]);

  // Xử lý thêm một trường mới vào danh sách
  const handleAddCustomField = () => {
    const trimmedName = newFieldName.trim();
    if (!trimmedName) return; // Bỏ qua nếu tên trường rỗng

    const field = { name: trimmedName, type: newFieldType };
    // Với loại checkbox, đính kèm các tùy chọn đã định nghĩa
    if (newFieldType === 'checkbox') {
      field.options = Array.isArray(newFieldOptions)
        ? newFieldOptions.filter(o => o && String(o).trim())
        : [];
    }

    // Thêm trường mới vào cuối danh sách, reset input form
    setFields((prevFields) => [...prevFields, field]);
    setNewFieldName('');
    setNewFieldType('text');
    setNewFieldOptions([]);
    setNewOptionText('');
  };

  // Xử lý xóa một trường khỏi danh sách theo chỉ số
  const handleRemoveCustomField = (index) => {
    setFields((prevFields) => prevFields.filter((_, i) => i !== index));
  };

  return (
    <div className="custom-form-requirements-box">
      {/* Nút radio chọn: không yêu cầu thêm thông tin */}
      <label className="inner-radio-label">
        <input
          type="radio"
          name="require_additional_info"
          checked={!requireAdditionalInfo}
          onChange={() => onRequireAdditionalInfoChange(false)}
        />
        <span className="custom-radio"></span>
        No requirements (One-click register)
      </label>

      {/* Nút radio chọn: yêu cầu điền biểu mẫu tùy chỉnh */}
      <label className="inner-radio-label">
        <input
          type="radio"
          name="require_additional_info"
          checked={requireAdditionalInfo}
          onChange={() => onRequireAdditionalInfoChange(true)}
        />
        <span className="custom-radio"></span>
        Require Custom Form
      </label>

      {/* Khu vực xây dựng form — chỉ hiển thị khi bật tùy chọn */}
      {requireAdditionalInfo && (
        <div className="custom-fields-builder">
          {/* Hàng nhập tên trường và chọn loại input */}
          <div className="builder-input-row">
            <input
              type="text"
              placeholder="Field name (e.g. Reason to attend)"
              value={newFieldName}
              onChange={(e) => setNewFieldName(e.target.value)}
            />
            <select
              value={newFieldType}
              onChange={(e) => setNewFieldType(e.target.value)}
            >
              <option value="text">Text</option>
              <option value="number">Number</option>
              <option value="checkbox">Checkbox</option>
            </select>
            <button type="button" className="btn-add-field" onClick={handleAddCustomField}>
              + Add
            </button>
          </div>

          {/* Hiển thị danh sách trường đã thêm */}
          {fields.length > 0 && (
            <div className="added-fields-list">
              {fields.map((field, idx) => (
                <div key={idx} className="added-field-item">
                  <span className="field-name-type">
                    <strong>{field.name}</strong> ({field.type})
                  </span>
                  <button
                    type="button"
                    className="btn-remove-field"
                    onClick={() => handleRemoveCustomField(idx)}
                  >
                    <i className="bi bi-x"></i>
                  </button>
                </div>
              ))}
            </div>
          )}
        </div>
      )}
    </div>
  );
};

export default CustomFormManager;
```

#### Đoạn mã cốt lõi — Backend: `EventController.php` (phương thức `store`)

File: `community-event-api/app/Http/Controllers/EventController.php`

```php
<?php

namespace App\Http\Controllers;

use App\Models\Event;
use App\Models\Category;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Validator;

class EventController extends Controller
{
    /**
     * Tạo một sự kiện mới.
     * Chỉ người dùng có role = 'organizer' mới được phép gọi endpoint này.
     * Hình ảnh sự kiện được upload và lưu vào storage/app/public/events/.
     */
    public function store(Request $request)
    {
        $user = $request->user();

        // Kiểm tra quyền: chỉ organizer mới được tạo sự kiện
        if ($user->role !== 'organizer') {
            return response()->json(['message' => 'Forbidden: Only organizers can create events'], 403);
        }

        // Xác thực dữ liệu đầu vào theo bộ quy tắc định nghĩa sẵn
        $validator = Validator::make($request->all(), [
            'name'                   => 'required|string|max:255',
            'description'            => 'nullable|string',
            'category_id'            => 'required|exists:categories,id',
            'location'               => 'required|string|max:255',
            'date_time'              => 'required|date',
            'capacity'               => 'required|integer|min:1',
            'status'                 => 'required|in:published,draft,cancelled,ended',
            'image'                  => 'nullable|image|max:5120',  // Tối đa 5MB
            'event_type'             => 'nullable|string|max:50',
            'require_additional_info'=> 'nullable|boolean',
            // custom_form_spec: cấu trúc JSON chứa danh sách trường tùy chỉnh từ CustomFormManager
            'custom_form_spec'       => 'nullable|string',
            'price'                  => 'nullable|numeric|min:0',
            'fees_and_taxes'         => 'nullable|integer|min:0',
        ]);

        if ($validator->fails()) {
            return response()->json($validator->errors(), 422);
        }

        // Xử lý upload ảnh sự kiện nếu có
        $imageUrl = null;
        if ($request->hasFile('image')) {
            $path = $request->file('image')->store('events', 'public');
            $imageUrl = '/storage/' . $path;
        }

        // Tạo bản ghi sự kiện mới, liên kết với organizer đang đăng nhập
        $event = Event::create([
            'name'                    => $request->name,
            'description'             => $request->description,
            'category_id'             => $request->category_id,
            'location'                => $request->location,
            'date_time'               => $request->date_time,
            'capacity'                => $request->capacity,
            'status'                  => $request->status,
            'event_type'              => $request->event_type ?? 'Free',
            'require_additional_info' => $request->boolean('require_additional_info'),
            // Lưu cấu trúc form tùy chỉnh dưới dạng JSON string
            'custom_form_spec'        => $request->custom_form_spec,
            'organizer_id'            => $user->id, // Lấy ID từ Sanctum Middleware
            'image_url'               => $imageUrl,
            'price'                   => $request->price ?? 0,
            'fees_and_taxes'          => $request->fees_and_taxes ?? 0,
        ]);

        return response()->json(['data' => $event], 201);
    }
}
```

---

### 4.3.2 Tính năng Đăng ký Sự kiện và Hàng đợi Tự động — Dành cho Người tham dự (User Feature)

#### Mô tả chức năng từ góc nhìn người dùng

Người tham dự (Attendee) truy cập `attendee-client`, tìm kiếm và đăng ký tham gia sự kiện theo quy trình sau:

1. **Xem chi tiết sự kiện**: Nhấn vào card sự kiện → trang `EventDetail` hiển thị đầy đủ thông tin (mô tả, địa điểm, thời gian, số ghế còn lại, đánh giá).
2. **Điền biểu mẫu đăng ký**: Nếu sự kiện yêu cầu thông tin bổ sung, hệ thống render động các trường câu hỏi mà Nhà tổ chức đã thiết lập.
3. **Kết quả đăng ký**:
   - Nếu **còn chỗ trống**: Trạng thái `Pending` (sự kiện miễn phí chờ duyệt) hoặc chuyển hướng sang VNPay (sự kiện trả phí).
   - Nếu **hết chỗ**: Hệ thống tự động xếp vào danh sách chờ (`Waitlisted`) và thông báo vị trí xếp hàng.
4. **Thăng hạng tự động**: Khi một người hủy đăng ký, hệ thống tự động đôn người đầu hàng đợi lên trạng thái `Approved` và gửi email thông báo.

> **Hình 4.5:** *(Chụp màn hình — xem hướng dẫn bên dưới)* Giao diện trang chi tiết sự kiện (`EventDetail.jsx`) trên `attendee-client`, hiển thị thông tin sự kiện, biểu mẫu đăng ký tùy chỉnh và nút đăng ký.

**Hướng dẫn chụp ảnh Hình 4.5:**
> Mở ứng dụng `attendee-client` trên trình duyệt → đăng nhập tài khoản người tham dự → nhấn vào một sự kiện bất kỳ → trang chi tiết sự kiện hiện ra → chụp lại phần thông tin sự kiện và form đăng ký. Nếu sự kiện có custom form, hãy chọn sự kiện đó để ảnh minh họa rõ hơn.

> **Hình 4.6:** *(Chụp màn hình — xem hướng dẫn bên dưới)* Thông báo toast hiển thị kết quả đăng ký — thành công (xanh) hoặc vào danh sách chờ (xanh dương).

**Hướng dẫn chụp ảnh Hình 4.6:**
> Sau khi đăng ký thành công hoặc vào hàng đợi, góc trên-phải màn hình sẽ hiện thông báo toast. Chụp nhanh khi thông báo còn hiển thị.

#### Đoạn mã cốt lõi — Backend: `RegistrationController.php` (phương thức `register`)

File: `community-event-api/app/Http/Controllers/RegistrationController.php`

```php
<?php

namespace App\Http\Controllers;

use App\Models\Event;
use App\Models\Registration;
use App\Models\FormResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Mail;
use App\Mail\RegistrationApproved;

class RegistrationController extends Controller
{
    /**
     * Xử lý yêu cầu đăng ký tham gia sự kiện.
     *
     * Luồng xử lý:
     * 1. Dùng DB::transaction + lockForUpdate() để tránh Race Condition
     *    khi nhiều người đăng ký đồng thời vào cùng một sự kiện.
     * 2. Kiểm tra và validate câu trả lời biểu mẫu tùy chỉnh (nếu có).
     * 3. Nếu còn chỗ: tạo đăng ký với trạng thái Pending (miễn phí) hoặc Approved (trả phí).
     * 4. Nếu hết chỗ: tự động xếp vào danh sách chờ với vị trí FIFO.
     */
    public function register(Request $request, $eventId)
    {
        $user = $request->user();

        return DB::transaction(function () use ($request, $user, $eventId) {
            // lockForUpdate() khóa hàng CSDL trong transaction, ngăn ghi đè đồng thời
            $event = Event::lockForUpdate()->find($eventId);
            if (!$event) {
                return response()->json(['message' => 'Event not found'], 404);
            }

            // Ngăn đăng ký trùng lặp (trừ trường hợp đã hủy trước đó)
            $existing = Registration::where('event_id', $event->id)
                ->where('attendee_id', $user->id)
                ->first();

            if ($existing && $existing->status !== 'Cancelled') {
                return response()->json(['message' => 'You have already registered for this event'], 409);
            }

            // Validate câu trả lời biểu mẫu tùy chỉnh nếu sự kiện yêu cầu
            $additionalInfo = $request->input('additional_info');
            $questions = [];
            if ($event->require_additional_info && $event->custom_form_spec) {
                $formSpec = is_string($event->custom_form_spec)
                    ? json_decode($event->custom_form_spec, true)
                    : $event->custom_form_spec;

                $questions = $formSpec['questions'] ?? [];
                $errors = [];
                foreach ($questions as $index => $question) {
                    $isRequired = is_array($question) ? ($question['is_required'] ?? false) : false;
                    $fieldName = "additional_info_{$index}";
                    if ($isRequired && empty($request->input($fieldName))) {
                        $errors[$fieldName] = 'Please answer this required question.';
                    }
                }
                if (!empty($errors)) {
                    return response()->json(['message' => 'Please complete all required fields', 'errors' => $errors], 422);
                }

                // Thu thập câu trả lời vào mảng liên kết: {câu hỏi => câu trả lời}
                $additionalInfo = [];
                foreach ($questions as $index => $question) {
                    $questionText = is_string($question)
                        ? $question
                        : ($question['question'] ?? $question['name'] ?? "question_{$index}");
                    $additionalInfo[$questionText] = $request->input("additional_info_{$index}");
                }
            }

            // Đếm số ghế đã được xác nhận (không tính Cancelled và Rejected)
            $confirmedCount = Registration::where('event_id', $event->id)
                ->whereNull('waitlist_position')
                ->whereNotIn('status', ['Cancelled', 'Rejected'])
                ->count();

            if ($confirmedCount < $event->capacity) {
                // Còn chỗ: xác định trạng thái ban đầu
                // Sự kiện miễn phí → Pending (chờ organizer duyệt)
                // Sự kiện trả phí  → Approved (sau khi thanh toán)
                $isFree = $event->price === null || floatval($event->price) <= 0;
                $initialStatus = $isFree ? 'Pending' : 'Approved';

                $registration = Registration::create([
                    'event_id'        => $event->id,
                    'attendee_id'     => $user->id,
                    'status'          => $initialStatus,
                    'waitlist_position' => null,     // null = không trong hàng đợi
                    'additional_info' => $additionalInfo,
                ]);

                // Lưu từng câu trả lời vào bảng form_responses
                if (!empty($questions)) {
                    foreach ($questions as $qIndex => $q) {
                        $qText = is_string($q) ? $q : ($q['question'] ?? "question_{$qIndex}");
                        $qType = is_string($q) ? 'text' : ($q['type'] ?? 'text');
                        FormResponse::create([
                            'registration_id' => $registration->id,
                            'field_name'      => $qText,
                            'field_type'      => $qType,
                            'response_value'  => $additionalInfo[$qText] ?? null,
                        ]);
                    }
                }

                return response()->json([
                    'message' => $isFree
                        ? 'Registration request submitted. Please wait for approval.'
                        : 'Registration completed successfully!',
                    'data' => $registration
                ], 201);
            }

            // Hết chỗ → Xếp vào cuối hàng đợi (thuật toán FIFO)
            $nextPosition = Registration::where('event_id', $event->id)
                ->whereNotNull('waitlist_position')
                ->max('waitlist_position');
            $nextPosition = ($nextPosition ?? 0) + 1; // Vị trí tiếp theo trong hàng đợi

            $registration = Registration::create([
                'event_id'          => $event->id,
                'attendee_id'       => $user->id,
                'status'            => 'Waitlisted',
                'waitlist_position' => $nextPosition,
                'additional_info'   => $additionalInfo,
            ]);

            return response()->json([
                'message'          => 'Event is fully booked. You have been added to the waitlist!',
                'waitlist_position' => $nextPosition,
                'data'             => $registration,
            ], 201);
        });
    }

    /**
     * Thăng hạng người đầu tiên trong hàng đợi lên trạng thái Approved.
     * Được gọi tự động khi một người hủy đăng ký hoặc bị từ chối.
     */
    private function promoteFromWaitlist(int $eventId): void
    {
        // Tìm người có vị trí thấp nhất (= số nhỏ nhất = vào trước nhất)
        $first = Registration::where('event_id', $eventId)
            ->where('status', 'Waitlisted')
            ->whereNotNull('waitlist_position')
            ->orderBy('waitlist_position', 'asc')
            ->lockForUpdate()
            ->first();

        if (!$first) return; // Hàng đợi trống, không làm gì

        // Chuyển trạng thái lên Approved và xóa vị trí hàng đợi
        $first->update(['status' => 'Approved', 'waitlist_position' => null]);

        // Gửi email thông báo cho người được thăng hạng
        if ($first->attendee && $first->attendee->email) {
            Mail::to($first->attendee->email)->send(new RegistrationApproved($first));
        }

        // Giảm vị trí của tất cả người còn lại trong hàng đợi xuống 1
        Registration::where('event_id', $eventId)
            ->where('status', 'Waitlisted')
            ->whereNotNull('waitlist_position')
            ->decrement('waitlist_position');
    }
}
```

---

## 4.4 Quản lý Dự án và Mã nguồn (Project Management & Source Code Management)

Để kiểm soát chặt chẽ tiến độ và duy trì chất lượng mã nguồn đạt chuẩn công nghiệp, nhóm thiết lập quy trình phối hợp khép kín giữa **Jira** (quản lý công việc) và **GitHub** (quản lý phiên bản mã nguồn).

---

### 4.4.1 Quản lý tiến độ với Jira

Toàn bộ yêu cầu phần mềm được phân rã thành các **Epic** đại diện cho các trục tính năng cốt lõi:

| Epic ID | Tên Epic | Mô tả |
|---------|----------|-------|
| **CEP-1** | AUTH | Xác thực người dùng, Sanctum token, Google OAuth |
| **CEP-2** | EVENT | Vòng đời sự kiện, danh mục, biểu mẫu tùy chỉnh |
| **CEP-3** | DISCOVERY | Tìm kiếm, lọc, xếp hạng đánh giá sự kiện |
| **CEP-4** | REGIST | Hàng đợi FIFO, thanh toán VNPay, email tự động |

Mỗi Epic được chia thành các **Story** và **Task** cụ thể, với tiêu chí nghiệm thu (Acceptance Criteria) rõ ràng. Nhóm vận hành theo chu kỳ **Sprint 2 tuần** trên bảng Kanban với các cột: `To Do → In Progress → In Review → Done`.

> **Hình 4.7:** *(Chụp màn hình — xem hướng dẫn bên dưới)* Bảng Kanban Sprint trên Jira, hiển thị các task ở các cột khác nhau, mỗi task gắn với Epic ID và được phân công cho thành viên cụ thể.

**Hướng dẫn chụp ảnh Hình 4.7:**
> Mở Jira → vào dự án EventHub → chọn "Board" (bảng Kanban) → chụp lại màn hình bảng Sprint, đảm bảo thấy rõ các cột To Do / In Progress / Done và ít nhất 5–10 task thẻ. Có thể chụp thêm ảnh "Backlog" để minh họa toàn bộ danh sách task.

> **Hình 4.8:** *(Chụp màn hình — xem hướng dẫn bên dưới)* Chi tiết một Task trên Jira — hiển thị tiêu đề, mô tả, Acceptance Criteria, người phụ trách và Epic liên kết.

**Hướng dẫn chụp ảnh Hình 4.8:**
> Trên Jira → nhấn vào một Task bất kỳ (ví dụ: CEP-4-01 "Implement waitlist logic") → chụp lại trang chi tiết Task, thấy rõ phần Description, Acceptance Criteria và trạng thái.

---

### 4.4.2 Quản lý mã nguồn chuyên nghiệp với Git Workflow

Nhóm quản lý mã nguồn thông qua **3 repository độc lập trên GitHub**, tương ứng với kiến trúc 3 thành phần của hệ thống: `community-event-api`, `attendee-client`, và `organizer-dashboard`.

**Chiến lược phân nhánh (Branching Strategy):**

```
main                    ← Production: chỉ chứa code đã kiểm thử hoàn chỉnh
└── develop             ← Staging: nhánh tích hợp trung tâm
    ├── feature/CEP-1-google-oauth
    ├── feature/CEP-2-dynamic-form
    ├── feature/CEP-4-vnpay-integration
    └── feature/CEP-4-waitlist-auto-promote
```

**Quy ước đặt tên nhánh:**
```
feature/[Jira-ID]-short-description
```
Ví dụ: `feature/CEP-4-vnpay-integration` (repo backend), `feature/CEP-2-dynamic-form` (repo organizer).

**Quy ước thông điệp Commit:**
```
[Jira-ID] [Action]: Mô tả chi tiết thay đổi
```
Ví dụ:
- `[CEP-4] Add: checksum verification logic for VNPay IPN endpoint`
- `[CEP-2] Fix: custom form spec JSON serialization on event update`
- `[CEP-1] Feat: implement Google OAuth callback with Sanctum token`

**Quy trình Code Review qua Pull Request:**
- Nhánh `develop` được bảo vệ — **không cho phép push trực tiếp**.
- Khi hoàn thành một tính năng, lập trình viên tạo **Pull Request (PR)** từ nhánh feature vào `develop`.
- PR bắt buộc phải được ít nhất **1 thành viên khác** review và approve trước khi merge.
- Review tập trung vào: logic nghiệp vụ, bảo mật, tối ưu truy vấn và coding conventions.

> **Hình 4.9:** *(Chụp màn hình — xem hướng dẫn bên dưới)* Danh sách các nhánh (branches) trên GitHub của repo `community-event-api`, cho thấy nhánh `main`, `develop` và các nhánh `feature/*` theo đúng quy ước đặt tên.

**Hướng dẫn chụp ảnh Hình 4.9:**
> Mở GitHub → vào repo `community-event-api` → nhấn tab "Branches" → chụp lại danh sách tất cả các nhánh. Lặp lại cho 2 repo còn lại nếu muốn đầy đủ hơn.

> **Hình 4.10:** *(Chụp màn hình — xem hướng dẫn bên dưới)* Lịch sử commit trên nhánh `develop` của một trong 3 repository, thể hiện rõ quy ước thông điệp commit với Jira ID.

**Hướng dẫn chụp ảnh Hình 4.10:**
> Mở GitHub → vào repo bất kỳ → chọn nhánh `develop` → nhấn "Commits" → chụp lại danh sách commit, đảm bảo thấy rõ ít nhất 5–8 commit với format `[CEP-X] Action: description`.

> **Hình 4.11:** *(Chụp màn hình — xem hướng dẫn bên dưới)* Danh sách Pull Request đã được merge thành công, thể hiện quy trình Code Review của nhóm.

**Hướng dẫn chụp ảnh Hình 4.11:**
> Mở GitHub → vào repo bất kỳ → nhấn tab "Pull requests" → chọn "Closed" → chụp lại danh sách các PR đã đóng/merge, thấy rõ tên PR, người tạo, người review và ngày merge.

---

**Kết luận Chương 4:**

Sự kết hợp giữa kiến trúc 3 thành phần bóc tách độc lập, quy trình Git Feature Branch Workflow chặt chẽ và quản lý dự án với Jira đã giúp nhóm phát triển làm chủ tiến độ, đảm bảo chất lượng mã nguồn và xây dựng hệ thống EventHub đạt độ ổn định cao, sẵn sàng đưa vào vận hành thực tế.
