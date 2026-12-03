# SmartClinic — Ứng Dụng Y Tế Số Đa Nền Tảng

**SmartClinic** là ứng dụng di động đa nền tảng (Android, iOS & Web) được xây dựng bằng **Expo (SDK 58)**, **React Native (0.88)** và **TypeScript Strict**, giúp số hóa toàn diện quy trình khám chữa bệnh: từ sàng lọc triệu chứng với trợ lý AI, đặt lịch khám chuyên khoa, thanh toán VietQR, check-in bằng mã QR tại quầy, đến quản lý hồ sơ bệnh án điện tử (EHR), kết quả xét nghiệm và tủ thuốc gia đình.

---

## Tính Năng Chính

### 1. Hệ thống 4 Vai Trò (`patient`, `reception`, `doctor`, `admin`)
* **Bệnh nhân (Patient):**
  * Tra cứu bác sĩ theo chuyên khoa, xem đánh giá, lịch trực và dẫn đường tới cổng/hầm gửi xe bệnh viện.
  * Đặt lịch khám theo ngày & khung giờ còn trống (tự động ẩn khung giờ đã qua và chặn đặt trùng khung giờ).
  * Thanh toán đa phương thức: **VietQR qua PayOS** (đồng bộ trạng thái đơn hàng), VNPAY, MoMo hoặc giữ chỗ đối chiếu **BHYT / VssID** tại quầy.
  * Nhận phiếu khám điện tử có **mã QR check-in**, theo dõi thông báo nhắc lịch hẹn, quản lý **hồ sơ gia đình** và **tủ thuốc / lịch uống thuốc**.
  * Xem **hồ sơ bệnh án điện tử (EHR)**, đơn thuốc và kết quả xét nghiệm hình ảnh/PDF từ Supabase Storage.
  * Bảo vệ quyền riêng tư với cơ chế **PII Masking** (mặc định che số CCCD và mã thẻ BHYT).
* **Tiếp tân (Reception):**
  * Quét mã QR tiếp đón bệnh nhân tại quầy, tìm kiếm tiếng Việt, lọc theo trạng thái và in/xuất phiếu số thứ tự hàng đợi.
* **Bác sĩ (Doctor):**
  * Quản lý hàng đợi bệnh nhân đã check-in, xem nhanh bệnh án & cảnh báo dị ứng, ghi chẩn đoán, kê đơn thuốc điện tử và tải lên kết quả cận lâm sàng (PDF/hình ảnh).
* **Quản trị viên (Admin):**
  * Theo dõi biểu đồ KPI vận hành, quản lý danh sách bác sĩ, duyệt đánh giá, phân ca trực và quản lý cơ sở y tế.

### 2. Trợ Lý AI Sàng Lọc Triệu Chứng
* Hỗ trợ phân luồng chuyên khoa, câu hỏi làm rõ triệu chứng và cảnh báo an toàn y khoa.
* Tích hợp **Gemini AI** thông qua **Supabase Edge Function** (`supabase/functions/ai-triage`) đảm bảo không lộ API key phía client, kết hợp cơ chế fallback cục bộ.

### 3. Kiến Trúc Cloud + Offline-First
* Hỗ trợ chạy ở chế độ **Cloud (Supabase)** với Auth, PostgreSQL, Row Level Security (RLS), RPC và Storage.
* Hỗ trợ chế độ **Demo / Offline-First** (`EXPO_PUBLIC_DATA_MODE=demo`) lưu trữ bền vững bằng `AsyncStorage` để trải nghiệm ngay mà không cần cấu hình backend.

---

## Công Nghệ Sử Dụng

* **Mobile / Client:** Expo SDK 58, React Native 0.88, React 19, TypeScript 6 (Strict Mode), React Native `Animated` API (60 FPS, `useNativeDriver: true`).
* **Cloud Backend:** Supabase (Auth, PostgreSQL, RLS Policies, RPC, Storage, Edge Functions).
* **Payment Backend:** Node.js + Express (`server/`) tích hợp cổng thanh toán **PayOS VietQR** & webhook xác nhận.
* **Chất lượng mã nguồn:** ESLint 9 (`eslint-config-expo`), TypeScript `tsc --noEmit`.

---

## Cấu Trúc Thư Mục

```text
├── App.tsx                 # Điểm vào ứng dụng và điều hướng đa vai trò
├── app.json / eas.json     # Cấu hình Expo & EAS Build
├── .env.example            # Mẫu biến môi trường cho client
├── assets/                 # Biểu tượng ứng dụng, adaptive icon & splash screen
├── src/
│   ├── components/         # UI dùng chung, thẻ y tế, biểu đồ, modal xét nghiệm & animation
│   ├── context/            # AppContext quản lý trạng thái toàn cục & đồng bộ cloud/local
│   ├── data/               # Dữ liệu mẫu bệnh viện, chuyên khoa, bác sĩ
│   ├── screens/            # Các màn hình Auth, Booking, Main Tabs, Patient/Staff, Role Dashboards
│   ├── services/           # Supabase services, AI triage client, apiClient, imagePicker
│   ├── theme/              # Design tokens (màu sắc, typography, spacing)
│   ├── types/              # Định nghĩa kiểu TypeScript cho AI & Lab Results
│   └── utils/              # Kiểm tra slot khám, validation, thông báo, bản đồ & chia sẻ
├── supabase/               # SQL migrations, RLS policies, Edge Function & scripts kiểm thử
└── server/                 # Express REST API & PayOS VietQR payment server
```

---

## Hướng Dẫn Cài Đặt & Chạy Dự Án

### 1. Cài đặt phụ thuộc
```bash
npm install
```

### 2. Cấu hình biến môi trường
Tạo file `.env.local` từ mẫu `.env.example`:
```bash
cp .env.example .env.local
```
* Mặc định `EXPO_PUBLIC_DATA_MODE=demo` để chạy trực tiếp với dữ liệu mẫu.
* Khi kết nối Supabase thật, chuyển `EXPO_PUBLIC_DATA_MODE=cloud` và điền `EXPO_PUBLIC_SUPABASE_URL`, `EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY` *(tuyệt đối không đặt `service_role` key hoặc mật khẩu DB trong `EXPO_PUBLIC_*` và không commit `.env.local`)*.

### 3. Khởi chạy ứng dụng
```bash
npm start          # Mở Expo Dev Server
npm run android    # Chạy trên Android Emulator / thiết bị
npm run ios        # Chạy trên iOS Simulator
npm run web        # Chạy bản Web
```

### 4. Chạy Server PayOS (tùy chọn)
```bash
cd server
npm install
npm run dev
```

### 5. Kiểm tra chất lượng mã nguồn
```bash
npm run typecheck  # Kiểm tra TypeScript (tsc --noEmit)
npm run lint       # Kiểm tra ESLint (0 warnings)
npm run build      # Typecheck + Export bundle web
```

---

## Tác Giả

* **Đặng Thanh Vũ** — [@thanhvuvn](https://github.com/thanhvuvn)
* Giấy phép: [MIT License](LICENSE)
