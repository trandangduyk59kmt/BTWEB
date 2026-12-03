# BÀI TẬP LỚN - LẬP TRÌNH WEB

**Đề tài:** Xây dựng hạ tầng máy chủ, triển khai đa tên miền (Multi-domain Hosting) và tích hợp dịch vụ API


---

## THÔNG TIN SINH VIÊN THỰC HIỆN

- **Họ và tên:** Trần Đăng Duy

- **Mã sinh viên:** K235480106012

- **Lớp:** K59.KTP

- **Học phần:** Lập trình web

- **Môi trường ảo hóa:** VMware Workstation (Ubuntu Server 24.04 LTS)

- **Tên miền thật:** dangduyk59kmt.click

- **Website 1:** https://web1.dangduyk59kmt.click

- **Website 2 (kèm API):** https://web2.dangduyk59kmt.click

- **Endpoint API:** https://web2.dangduyk59kmt.click/api/tacke

- **phpMyAdmin:** https://pma.dangduyk59kmt.click

- **Node-RED:** https://nodered.dangduyk59kmt.click

---

---

## TỔNG QUAN KIẾN TRÚC HỆ THỐNG

Hệ thống được triển khai trên một máy ảo Ubuntu Server chạy bằng VMware Workstation. Toàn bộ dịch vụ chạy bằng Docker Compose, được công khai ra Internet thông qua Cloudflare Tunnel (cloudflared) mà không cần mở cổng (port forwarding) trên router.

Luồng truy cập của người dùng:

```
Người dùng (Trình duyệt)
        |
        v
Cloudflare (DNS + Tunnel) -- dangduyk59kmt.click
        |
        v
Container cloudflared (trong máy ảo Ubuntu)
        |
        +--> web1.dangduyk59kmt.click   --> nginx (virtual host web1)
        |
        +--> web2.dangduyk59kmt.click   --> nginx (virtual host web2)
        |                                      |
        |                                      +--> /api/  --> proxy_pass --> nodered:1880
        |
        +--> pma.dangduyk59kmt.click    --> phpmyadmin:80  --> mariadb:3306
        |
        +--> nodered.dangduyk59kmt.click --> nodered:1880 (giao diện soạn flow)
```

Danh sách các dịch vụ (container):

- **nginx:** Web server, chạy 02 virtual host cho 02 tên miền phụ và làm reverse proxy cho API.

- **nodered:** Xây dựng RESTful API bằng các node http in, function, http response.

- **mariadb:** Hệ quản trị cơ sở dữ liệu.

- **phpmyadmin:** Công cụ quản trị MariaDB bằng giao diện web.

- **cloudflared:** Tạo Cloudflare Tunnel đưa các dịch vụ ra Internet bằng tên miền thật.

---

# BÀI TẬP 1: XÂY DỰNG HẠ TẦNG MÁY CHỦ VÀ TRIỂN KHAI ĐA TÊN MIỀN

## Bước 1: Cài đặt VMware Workstation trên máy tính Windows

Tải bộ cài VMware Workstation từ trang chủ của Broadcom, chạy file cài đặt và nhấn **Next** qua các bước (chấp nhận điều khoản, chọn thư mục cài đặt, nhấn **Install**, sau đó nhấn **Finish**).

<img width="1917" height="1078" alt="image" src="images/image_001.png" />

Tải bộ cài VMware Workstation

<img width="1917" height="1078" alt="image" src="images/image_002.png" />


Giao diện VMware Workstation sau khi cài đặt xong


## Bước 2: Tải file ISO Ubuntu Server 24.04 LTS

Truy cập trang `https://ubuntu.com/download/server`, tải file ISO **Ubuntu Server 24.04 LTS** (ví dụ `ubuntu-24.04-live-server-amd64.iso`) và lưu vào thư mục `D:\ISO`.

<img width="1917" height="1078" alt="image" src="images/image_003.png" />

Trang tải Ubuntu Server 24.04 LTS



---

## Bước 3: Tạo máy ảo mới trên VMware Workstation

Thực hiện lần lượt các thao tác sau:

- Mở VMware Workstation, chọn **File** → **New Virtual Machine...**

- Chọn **Typical (recommended)** → nhấn **Next**.

- Chọn **Installer disc image file (iso)** → nhấn **Browse...** chọn file ISO Ubuntu Server đã tải → nhấn **Next**.

- Ở mục **Virtual machine name** nhập: `BTL_Web_TranDangDuy_K235480106012`, chọn vị trí lưu máy ảo → nhấn **Next**.

- Ở mục **Maximum disk size** nhập `40 GB`, chọn **Store virtual disk as a single file** → nhấn **Next**.

- Nhấn **Customize Hardware...** và thiết lập: **Memory = 4096 MB**, **Processors = 2**, **Network Adapter = NAT**.

- Nhấn **Close** → **Finish** để hoàn tất tạo máy ảo.

<img width="1917" height="1078" alt="image" src="images/image_004.png" />

Mở hộp thoại tạo máy ảo mới New Virtual Machine

<img width="1917" height="1078" alt="image" src="images/image_005.png" />

Chọn file ISO Ubuntu Server cho máy ảo

<img width="1917" height="1078" alt="image" src="images/image_006.png" />

Đặt tên máy ảo theo họ tên và mã sinh viên

<img width="1917" height="1078" alt="image" src="images/image_007.png" />

Thiết lập dung lượng ổ đĩa 40GB cho máy ảo

<img width="1917" height="1078" alt="image" src="images/image_008.png" />

Máy ảo đã được tạo thành công trên VMware

---

## Bước 4: Cài đặt hệ điều hành Ubuntu Server trên máy ảo

Nhấn **Power on this virtual machine** để khởi động máy ảo, sau đó thực hiện lần lượt các bước trong trình cài đặt:

- **Language:** chọn `English` → Enter.

- **Keyboard configuration:** giữ mặc định `English (US)` → chọn **Done**.

- **Choose type of install:** chọn `Ubuntu Server` → **Done**.

- **Network configuration:** giữ mặc định (DHCP, nhận IP từ VMware NAT) → **Done**.

- **Proxy address:** để trống → **Done**.

- **Mirror address:** giữ mặc định → **Done**.

- **Guided storage configuration:** chọn `Use an entire disk` → **Done** → **Continue**.

- **Profile setup:** nhập thông tin tài khoản:

  - Your name: `Tran Dang Duy`

  - Your server's name: `ubuntu-duy`

  - Pick a username: `duy`

  - Password: tự đặt mật khẩu và ghi nhớ.

- **SSH configuration:** tích chọn **Install OpenSSH server** → **Done**.

- **Featured server snaps:** không chọn gì → **Done**.

- Đợi quá trình cài đặt hoàn tất, chọn **Reboot Now**.

Khởi động máy ảo Ubuntu Server lần đầu

<img width="1917" height="1078" alt="image" src="images/image_009.png" />

<img width="1917" height="1078" alt="image" src="images/image_010.png" />

Quá trình cài đặt Ubuntu Server hoàn tất

---

## Bước 5: Đăng nhập, cập nhật hệ thống và kiểm tra địa chỉ IP

Sau khi khởi động lại, đăng nhập bằng tài khoản `duy`. Chạy các lệnh sau trong máy ảo Ubuntu:

```bash
sudo apt update && sudo apt upgrade -y
sudo timedatectl set-timezone Asia/Ho_Chi_Minh
date
ip a
```



Ghi lại địa chỉ IP của card mạng `ens33` (ví dụ `192.168.x.x`).

<img width="1917" height="1078" alt="image" src="images/image_011.png" />

Kiểm tra địa chỉ IP của máy ảo bằng lệnh ip a

Để thao tác sao chép và dán lệnh thuận tiện hơn, mở **Command Prompt (CMD)** trên Windows và kết nối SSH vào máy ảo (thay `192.168.x.x` bằng IP vừa ghi lại):

```cmd
ssh duy@192.168.48.134
```

Nhập `yes` khi được hỏi xác nhận, sau đó nhập mật khẩu. Từ bước này có thể gõ lệnh trực tiếp trong CMD đã kết nối SSH.

<img width="1917" height="1078" alt="image" src="images/image_012.png" />

Kết nối SSH từ CMD trên Windows vào máy ảo Ubuntu

---

## Bước 6: Cài đặt Docker và Docker Compose

**6.1. Gỡ các gói cũ (nếu có):**

```bash
for pkg in docker.io docker-doc docker-compose podman-docker containerd runc; do sudo apt-get remove -y $pkg; done
```

**6.2. Cài các gói phụ trợ và thêm khóa GPG chính thức của Docker:**

```bash
sudo apt-get install -y ca-certificates curl

sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc
```

**6.3. Thêm kho lưu trữ (repository) của Docker:**

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
```

**6.4. Cài đặt Docker Engine, Docker Compose plugin:**

```bash
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

**6.5. Cho phép user `duy` chạy Docker không cần `sudo`:**

```bash
sudo usermod -aG docker $USER
newgrp docker
```

**6.6. Kiểm tra phiên bản và chạy thử container:**

```bash
docker --version

docker compose version

docker run hello-world
sudo systemctl status docker --no-pager
```

<img width="1917" height="1078" alt="image" src="images/image_013.png" />


Thêm khóa GPG và kho lưu trữ của Docker

<img width="1917" height="1078" alt="image" src="images/image_014.png" />

Cài đặt Docker Engine và Docker Compose plugin


<img width="1917" height="1078" alt="image" src="images/image_015.png" />

Kiểm tra phiên bản Docker và Docker Compose dịch vụ đang chạy

---

## Bước 7: Tạo cấu trúc thư mục dự án

Tên thư mục gốc chứa họ tên của sinh viên: `BTL_Web_TranDangDuy`.

```bash
cd ~
mkdir -p BTL_Web_TranDangDuy/{nginx/conf.d,web1,web2,nodered/data,mariadb/data,images}

cd BTL_Web_TranDangDuy

sudo chown -R 1000:1000 nodered/data

sudo apt-get install -y tree && tree -L 2
```

Cấu trúc thư mục sau khi tạo:

```
BTL_Web_TranDangDuy/
├── docker-compose.yml
├── images/
├── mariadb/
│   └── data/
├── nginx/
│   └── conf.d/
│       └── default.conf
├── nodered/
│   └── data/
├── web1/
│   └── index.html
└── web2/
    └── index.html
```

<img width="1917" height="1078" alt="image" src="images/image_016.png" />

Tạo cấu trúc thư mục dự án BTL_Web_TranDangDuy

<img width="1917" height="1078" alt="image" src="images/image_017.png" />

Hiển thị cây thư mục dự án bằng lệnh tree

---

## Bước 8: Đưa tên miền dangduyk59kmt.click về Cloudflare

**8.1. Đăng ký/sở hữu tên miền:** Tên miền thực tế sử dụng trong bài là `dangduyk59kmt.click`.

**8.2. Thêm tên miền vào Cloudflare:**

- Đăng nhập (hoặc tạo tài khoản) tại `https://dash.cloudflare.com`.

- Chọn **Add a domain** (Onboard a domain) → nhập `dangduyk59kmt.click` → **Continue**.

- Chọn gói **Free** → **Continue**.

- Cloudflare hiển thị 02 Nameserver (ví dụ `xxx.ns.cloudflare.com`). Ghi lại 02 Nameserver này.

**8.3. Đổi Nameserver tại nhà cung cấp tên miền:**

- Đăng nhập trang quản trị của nhà cung cấp tên miền (nơi đã mua `dangduyk59kmt.click`).

- Vào phần quản lý **Nameserver / DNS** → chọn **Custom nameservers**.

- Thay Nameserver mặc định bằng 02 Nameserver của Cloudflare → **Save**.

- Quay lại Cloudflare, nhấn **Check nameservers now** và chờ trạng thái chuyển sang **Active**.

<img width="1917" height="1078" alt="image" src="images/image_018.png" />

Thêm tên miền dangduyk59kmt.click vào Cloudflare

<img width="1917" height="1078" alt="image" src="images/image_019.png" />

Chọn gói Free của Cloudflare

<img width="1917" height="1078" alt="image" src="images/image_020.png" />

Hai Nameserver do Cloudflare cấp cho tên miền

<img width="1917" height="1078" alt="image" src="images/image_021.png" />

Tên miền ở trạng thái Active trên Cloudflare



---

## Bước 9: Tạo Cloudflare Tunnel và lấy Token

- Vào **Networks** → **Tunnels** → **Create a tunnel**.

- Chọn loại **Cloudflared** → **Next**.

- Đặt tên tunnel: `btl-web-trandangduy` → **Save tunnel**.

- Ở bước **Install and run connectors**, chọn môi trường **Docker**. Cloudflare hiển thị lệnh dạng:

```
docker run cloudflare/cloudflared:latest tunnel --no-autoupdate run --token eyJhIjoi.....
```

- Sao chép đoạn **token** (chuỗi dài sau `--token`) và lưu lại để dán trực tiếp vào file `docker-compose.yml` ở bước sau.


<img width="1917" height="1078" alt="image" src="images/image_022.png" />

Đặt tên Tunnel btl-web-trandangduy

<img width="1917" height="1078" alt="image" src="images/image_023.png" />

Lấy token của Tunnel ở mục Docker

---

## Bước 10: Viết file docker-compose.yml

Tạo file `docker-compose.yml` trong thư mục dự án:

```bash
cd ~/BTL_Web_TranDangDuy
nano docker-compose.yml
```

Dán nội dung sau:

```yaml
services:
  nginx:
    image: nginx:latest
    container_name: nginx
    restart: unless-stopped
    ports:
      - "80:80"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./web1:/usr/share/nginx/html/web1:ro
      - ./web2:/usr/share/nginx/html/web2:ro
    depends_on:
      - nodered

  nodered:
    image: nodered/node-red:latest
    container_name: nodered
    restart: unless-stopped
    ports:
      - "1880:1880"
    environment:
      - TZ=Asia/Ho_Chi_Minh
    volumes:
      - ./nodered/data:/data

  mariadb:
    image: mariadb:11
    container_name: mariadb
    restart: unless-stopped
    environment:
      MARIADB_ROOT_PASSWORD: Duy@12345
      MARIADB_DATABASE: btl_web
      MARIADB_USER: duy
      MARIADB_PASSWORD: Duy@12345
      TZ: Asia/Ho_Chi_Minh
    volumes:
      - ./mariadb/data:/var/lib/mysql

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: phpmyadmin
    restart: unless-stopped
    ports:
      - "8080:80"
    environment:
      PMA_HOST: mariadb
      PMA_PORT: 3306
    depends_on:
      - mariadb

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: cloudflared
    restart: unless-stopped
    command: tunnel --no-autoupdate run --token eyJhIjoiNjBhYWRlZDBlODY0ZjYwMDE0OGUyYzY0YmI2OTc0ODciLCJ0IjoiZjRhNTM3ZmQtMDZiZi00NDcyLWEzYWItNThlMDgwMDIyMzllIiwicyI6Ik5tTXdOekl5WVRRdFptTTNNeTAwTTJWa0xXSmxZalF0TXpjNU1tUmhPV1JsWWpBMSJ9
    depends_on:
      - nginx
      - nodered
      - phpmyadmin
```

Lưu file: nhấn `Ctrl + O` → `Enter` → `Ctrl + X`.

Kiểm tra cú pháp file:

```bash
docker compose config --quiet && echo "docker-compose.yml hop le"
```

<img width="1917" height="1078" alt="image" src="images/image_024.png" />

Nội dung file docker-compose.yml với token Cloudflare

<img width="1917" height="1063" alt="image" src="images/image_025.png" />

Kiểm tra cú pháp file docker-compose.yml hợp lệ

---

## Bước 11: Cấu hình Nginx chạy 02 Virtual Host

Tạo file cấu hình Nginx:

```bash
nano nginx/conf.d/default.conf
```

Nội dung (mỗi khối `server` tương ứng một tên miền phụ, `root` trỏ vào thư mục website riêng):

```nginx
# ===== Virtual Host 1: web1.dangduyk59kmt.click =====
server {
    listen 80;
    server_name web1.dangduyk59kmt.click;

    root /usr/share/nginx/html/web1;
    index index.html;

    access_log /var/log/nginx/web1.access.log;
    error_log  /var/log/nginx/web1.error.log;

    location / {
        try_files $uri $uri/ =404;
    }
}

# ===== Virtual Host 2: web2.dangduyk59kmt.click =====
server {
    listen 80;
    server_name web2.dangduyk59kmt.click;

    root /usr/share/nginx/html/web2;
    index index.html;

    access_log /var/log/nginx/web2.access.log;
    error_log  /var/log/nginx/web2.error.log;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

<img width="1917" height="1078" alt="image" src="images/image_026.png" />

Nội dung cấu hình 02 virtual host trong Nginx

---

## Bước 12: Viết mã nguồn 02 website

**12.1. Website 1 (web1) - Giới thiệu sinh viên:**

```bash
nano web1/index.html
```

```html
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Website 1 - Trần Đăng Duy - K235480106012</title>
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; }
        body {
            font-family: Arial, Helvetica, sans-serif;
            background: linear-gradient(135deg, #1e3c72, #2a5298);
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #333;
        }
        .card {
            background: #fff;
            width: 90%;
            max-width: 560px;
            padding: 36px;
            border-radius: 14px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
            text-align: center;
        }
        h1 { color: #1e3c72; margin-bottom: 8px; }
        h2 { color: #2a5298; font-size: 18px; margin-bottom: 22px; }
        table { width: 100%; border-collapse: collapse; text-align: left; }
        td { padding: 10px 8px; border-bottom: 1px solid #e5e5e5; }
        td:first-child { font-weight: bold; width: 40%; color: #1e3c72; }
        .domain { margin-top: 20px; font-size: 14px; color: #666; }
    </style>
</head>
<body>
    <div class="card">
        <h1>WEBSITE 1</h1>
        <h2>BÀI TẬP LỚN - LẬP TRÌNH WEB</h2>
        <table>
            <tr><td>Họ và tên</td><td>Trần Đăng Duy</td></tr>
            <tr><td>Mã sinh viên</td><td>K235480106012</td></tr>
            <tr><td>Lớp</td><td>K59.KTP</td></tr>
            <tr><td>Tên học phần</td><td>Lập trình web</td></tr>
        </table>
        <p class="domain">Tên miền: web1.dangduyk59kmt.click</p>
    </div>
</body>
</html>
```

**12.2. Website 2 (web2) - phiên bản ban đầu của Bài tập 1:**

```bash
nano web2/index.html
```

```html
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Website 2 - Trần Đăng Duy - K235480106012</title>
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; }
        body {
            font-family: Arial, Helvetica, sans-serif;
            background: linear-gradient(135deg, #134e5e, #71b280);
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #333;
        }
        .card {
            background: #fff;
            width: 90%;
            max-width: 560px;
            padding: 36px;
            border-radius: 14px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
            text-align: center;
        }
        h1 { color: #134e5e; margin-bottom: 8px; }
        h2 { color: #2f7d5b; font-size: 18px; margin-bottom: 22px; }
        table { width: 100%; border-collapse: collapse; text-align: left; }
        td { padding: 10px 8px; border-bottom: 1px solid #e5e5e5; }
        td:first-child { font-weight: bold; width: 40%; color: #134e5e; }
        .domain { margin-top: 20px; font-size: 14px; color: #666; }
    </style>
</head>
<body>
    <div class="card">
        <h1>WEBSITE 2</h1>
        <h2>BÀI TẬP LỚN - LẬP TRÌNH WEB</h2>
        <table>
            <tr><td>Họ và tên</td><td>Trần Đăng Duy</td></tr>
            <tr><td>Mã sinh viên</td><td>K235480106012</td></tr>
            <tr><td>Lớp</td><td>K59.KTP</td></tr>
            <tr><td>Tên học phần</td><td>Lập trình web</td></tr>
        </table>
        <p class="domain">Tên miền: web2.dangduyk59kmt.click</p>
    </div>
</body>
</html>
```

<img width="1917" height="1078" alt="image" src="images/image_027.png" />

Soạn mã nguồn HTML của Website 1

<img width="1917" height="1078" alt="image" src="images/image_028.png" />

Soạn mã nguồn HTML của Website 2

---

## Bước 13: Khởi chạy toàn bộ dịch vụ bằng Docker Compose

Kiểm tra cấu hình Nginx hợp lệ trước khi chạy (chạy thử bằng container tạm):

```bash
docker run --rm -v $(pwd)/nginx/conf.d:/etc/nginx/conf.d:ro nginx:latest nginx -t
```

Khởi chạy tất cả dịch vụ:

```bash
docker compose up -d
```

Theo dõi quá trình tải image và khởi tạo container:

```bash
docker compose ps
```

```bash
docker ps
```

```bash
docker compose logs cloudflared --tail 20
```

Khi log của `cloudflared` hiển thị các dòng `Registered tunnel connection`, tunnel đã kết nối thành công tới Cloudflare.

<img width="1917" height="1078" alt="image" src="images/image_029.png" />

Kiểm tra cấu hình Nginx hợp lệ

<img width="1917" height="1078" alt="image" src="images/image_030.png" />

Chạy lệnh docker compose up -d khởi chạy các dịch vụ

<img width="1917" height="1078" alt="image" src="images/image_031.png" />

Danh sách 05 container đang chạy bằng docker compose ps

<img width="1917" height="1078" alt="image" src="images/image_032.png" />

Log cloudflared báo Registered tunnel connection

Kiểm tra truy cập nội bộ trong máy ảo:

```bash
curl -H "Host: web1.dangduyk59kmt.click" http://localhost

curl -H "Host: web2.dangduyk59kmt.click" http://localhost
```
<img width="1917" height="1078" alt="image" src="images/image_033.png" />

Kiểm tra Nginx trả về đúng nội dung của web1 và web2 trong máy ảo

---

## Bước 14: Cấu hình Public Hostname cho Tunnel (định tuyến tên miền)

Trên Cloudflare Zero Trust, vào **Networks** → **Tunnels** → chọn tunnel `btl-web-trandangduy` → **Edit** → tab **Public Hostname** (hoặc **Published application routes**) → **Add a public hostname**. Tạo lần lượt 04 hostname:

| Subdomain | Domain | Type | URL (Service) |
|-----------|--------|------|---------------|
| web1 | dangduyk59kmt.click | HTTP | nginx:80 |
| web2 | dangduyk59kmt.click | HTTP | nginx:80 |
| pma | dangduyk59kmt.click | HTTP | phpmyadmin:80 |
| nodered | dangduyk59kmt.click | HTTP | nodered:1880 |

Giải thích: vì container `cloudflared` nằm cùng mạng Docker Compose với các container khác nên dùng trực tiếp tên dịch vụ (`nginx`, `phpmyadmin`, `nodered`) thay cho `localhost`. Nginx phân biệt web1 và web2 dựa vào header `Host` (tên miền) nhờ cấu hình virtual host ở Bước 11.

<img width="1917" height="1078" alt="image" src="images/image_034.png" />

Trang của Tunnel

<img width="1917" height="1078" alt="image" src="images/image_035.png" />

Thêm Public Hostname web1 trỏ tới nginx:80

<img width="1917" height="1078" alt="image" src="images/image_036.png" />

Thêm Public Hostname web2 trỏ tới nginx:80

<img width="1917" height="1078" alt="image" src="images/image_037.png" />

Thêm Public Hostname pma trỏ tới phpmyadmin:80

<img width="1917" height="1078" alt="image" src="images/image_038.png" />

Thêm Public Hostname nodered trỏ tới nodered:1880

<img width="1917" height="1078" alt="image" src="images/image_039.png" />

Danh sách 04 Public Hostname đã cấu hình xong

Kiểm tra bản ghi DNS đã được Cloudflare tự động tạo (loại CNAME trỏ về tunnel) tại **DNS** → **Records**:

<img width="1917" height="1078" alt="image" src="images/image_040.png" />

Các bản ghi DNS CNAME tự động tạo cho tunnel

---

## Bước 15: Kiểm tra kết quả vận hành qua tên miền thật

Mở trình duyệt trên máy Windows (chụp toàn màn hình để thấy thanh địa chỉ, thanh tác vụ và ngày giờ hệ thống) và truy cập lần lượt:

- `https://web1.dangduyk59kmt.click`

- `https://web2.dangduyk59kmt.click`

- `https://pma.dangduyk59kmt.click`

- `https://nodered.dangduyk59kmt.click`

<img width="1917" height="1078" alt="image" src="images/image_041.png" />

Truy cập Website 1 qua tên miền web1.dangduyk59kmt.click

<img width="1917" height="1078" alt="image" src="images/image_042.png" />

Truy cập Website 2 qua tên miền web2.dangduyk59kmt.click

<img width="1917" height="1078" alt="image" src="images/image_043.png" />

Đăng nhập phpMyAdmin qua tên miền pma.dangduyk59kmt.click

<img width="1917" height="1078" alt="image" src="images/image_044.png" />


Giao diện Node-RED qua tên miền nodered.dangduyk59kmt.click

<img width="1917" height="1078" alt="image" src="images/image_045.png" />

Đăng nhập phpMyAdmin bằng tài khoản đã khai báo trong `docker-compose.yml`:

- Server: `mariadb`

- Username: `root` (hoặc `duy`)

- Password: `Duy@12345`

Kiểm tra bằng **CMD** trên Windows để xác nhận truy cập công khai thành công:

```cmd
curl https://web1.dangduyk59kmt.click
curl https://web2.dangduyk59kmt.click
```

<img width="1917" height="1078" alt="image" src="images/image_046.png" />

Kiểm tra phản hồi HTTP 200 của web1 và web2 bằng curl trong CMD

---

## TỔNG KẾT VÀ BÀI HỌC KINH NGHIỆM (BÀI TẬP 1)

**Kết quả đạt được:**

- Dựng thành công máy ảo Ubuntu Server 24.04 trên VMware Workstation.

- Cài đặt Docker và Docker Compose, khởi chạy đồng thời 05 dịch vụ: nginx, nodered, mariadb, phpmyadmin, cloudflared bằng một file `docker-compose.yml`.

- Cấu hình Nginx Virtual Host chạy độc lập 02 website tương ứng với 02 tên miền phụ `web1.dangduyk59kmt.click` và `web2.dangduyk59kmt.click`.

- Công khai hệ thống ra Internet bằng Cloudflare Tunnel với tên miền thật, không cần mở cổng trên router.

**Các lỗi kỹ thuật đã gặp, cách khắc phục và kiến thức rút ra:**

- **Lỗi `permission denied` khi chạy lệnh docker (không dùng sudo):**

  - Nguyên nhân: user `duy` chưa thuộc nhóm `docker`.

  - Khắc phục: chạy `sudo usermod -aG docker $USER` rồi `newgrp docker` (hoặc đăng nhập lại).

  - Bài học: cần phân quyền người dùng đúng khi làm việc với Docker daemon.

- **Container Node-RED liên tục khởi động lại với lỗi `EACCES: permission denied` trên thư mục `/data`:**

  - Nguyên nhân: Node-RED chạy bằng user có UID 1000 nhưng thư mục `nodered/data` trên máy chủ thuộc `root`.

  - Khắc phục: chạy `sudo chown -R 1000:1000 nodered/data` rồi `docker compose restart nodered`.

  - Bài học: khi mount volume cần chú ý quyền sở hữu thư mục giữa máy chủ và container.

- **Truy cập tên miền báo lỗi 502 Bad Gateway hoặc 1033 của Cloudflare:**

  - Nguyên nhân: để `localhost` trong mục Service của Public Hostname khiến `cloudflared` tìm dịch vụ trong chính container của nó; hoặc container `cloudflared` chưa kết nối tunnel.

  - Khắc phục: đổi thành tên dịch vụ trong Docker Compose (`nginx:80`, `phpmyadmin:80`, `nodered:1880`) và kiểm tra `docker compose logs cloudflared`.

  - Bài học: các container cùng mạng Compose giao tiếp với nhau bằng tên dịch vụ.

- **Tên miền chưa hoạt động sau khi đổi Nameserver:**

  - Nguyên nhân: DNS cần thời gian lan truyền (propagation).

  - Khắc phục: kiểm tra bằng `nslookup -type=ns dangduyk59kmt.click` và chờ trạng thái Active trên Cloudflare.

  - Bài học: thay đổi DNS không có hiệu lực tức thì.

- **Cả web1 và web2 hiển thị cùng một trang:**

  - Nguyên nhân: sai `server_name` hoặc quên mount thư mục `web2` vào container nginx.

  - Khắc phục: kiểm tra lại `default.conf` và mục `volumes` trong `docker-compose.yml`, sau đó `docker compose restart nginx`.

  - Bài học: Nginx chọn virtual host dựa vào header `Host` khớp với `server_name`.

**Kiến thức rút ra:**

- Hiểu quy trình triển khai hạ tầng từ ảo hóa, container hóa đến công khai dịch vụ ra Internet.

- Nắm được cơ chế Virtual Host của Nginx và cơ chế hoạt động của Cloudflare Tunnel.

- Biết cách đọc log (`docker compose logs`) để xác định và xử lý lỗi.

---

# BÀI TẬP 2: XÂY DỰNG VÀ TÍCH HỢP DỊCH VỤ API

> Bài tập 2 được thực hiện kế thừa trên toàn bộ hạ tầng của Bài tập 1 (cùng máy ảo, cùng `docker-compose.yml`, cùng tên miền và Cloudflare Tunnel).

**Mục tiêu:** Xây dựng RESTful API bằng Node-RED tại endpoint `https://web2.dangduyk59kmt.click/api/tacke`, định tuyến qua Nginx bằng `proxy_pass`, và hiển thị dữ liệu JSON lên giao diện website 2 bằng JavaScript (fetch API).

**Thuật toán tự thiết kế:** API trả về danh sách sinh viên cùng số tiền **học bổng** được tính từ điểm trung bình, sắp xếp giảm dần theo số tiền (thuật toán sắp xếp nổi bọt), có hỗ trợ tham số lọc `?min=` để chỉ lấy những sinh viên có học bổng từ mức tối thiểu trở lên.

Quy tắc tính học bổng:

- Điểm từ 9.0 trở lên: 3.000.000 đồng.

- Điểm từ 8.0 đến dưới 9.0: 2.000.000 đồng.

- Điểm từ 7.0 đến dưới 8.0: 1.000.000 đồng.

- Điểm dưới 7.0: 0 đồng.

---

## Bước 1: Kiểm tra và truy cập giao diện Node-RED

Kiểm tra container `nodered` đang chạy:

```bash
docker compose ps nodered
```

Mở trình duyệt truy cập `https://nodered.dangduyk59kmt.click` (hoặc `http://192.168.x.x:1880` bằng IP máy ảo) để vào trình soạn thảo flow.

<img width="1917" height="1078" alt="image" src="images/image_047.png" />


Container Node-RED đang chạy

<img width="1917" height="1078" alt="image" src="images/image_048.png" />

Giao diện soạn thảo flow của Node-RED

---

## Bước 2: Tạo flow mới và thêm node `http in`

- Nhấn dấu **+** cạnh các tab ở phía trên để thêm flow mới, nhấp đúp vào tab vừa tạo và đặt tên: `API_Tacke_TranDangDuy`.

- Từ bảng **Palette** bên trái, mở nhóm **network**, kéo node **http in** thả vào vùng làm việc.

- Nhấp đúp vào node `http in` và cấu hình:

  - **Method:** `GET`

  - **URL:** `/api/tacke`

  - **Name:** `GET /api/tacke`

- Nhấn **Done**.

<img width="1917" height="1078" alt="image" src="images/image_049.png" />

Tạo flow mới API_Tacke_TranDangDuy


<img width="1917" height="1078" alt="image" src="images/image_050.png" />

Cấu hình node http in với method GET và URL /api/tacke

---

## Bước 3: Thêm node `function` xử lý dữ liệu

- Từ nhóm **function**, kéo node **function** thả vào vùng làm việc, nối đầu ra của `http in` vào đầu vào của `function`.

- Nhấp đúp vào node `function`, đặt **Name:** `Tinh hoc bong va sap xep`.

- Ở tab **On Message**, xóa nội dung mặc định và dán đoạn mã sau:

```javascript
// ===== Dữ liệu đầu vào: danh sách sinh viên và điểm trung bình =====
var danhSach = [
    { name: "Trần Đăng Duy",     diem: 8.7 },
    { name: "Nguyễn Văn An",     diem: 9.2 },
    { name: "Lê Thị Bình",       diem: 7.4 },
    { name: "Phạm Quốc Cường",   diem: 6.5 },
    { name: "Hoàng Minh Đức",    diem: 8.1 },
    { name: "Vũ Thị Hạnh",       diem: 9.5 }
];

// ===== Hàm tính học bổng theo điểm =====
function tinhHocBong(diem) {
    if (diem >= 9.0) return 3000000;
    if (diem >= 8.0) return 2000000;
    if (diem >= 7.0) return 1000000;
    return 0;
}

// ===== Bước 1: Tạo danh sách kết quả {name, money} =====
var dssv = [];
for (var i = 0; i < danhSach.length; i++) {
    dssv.push({
        name: danhSach[i].name,
        money: tinhHocBong(danhSach[i].diem)
    });
}

// ===== Bước 2: Sắp xếp giảm dần theo money (sắp xếp nổi bọt) =====
for (var a = 0; a < dssv.length - 1; a++) {
    for (var b = 0; b < dssv.length - 1 - a; b++) {
        if (dssv[b].money < dssv[b + 1].money) {
            var tam = dssv[b];
            dssv[b] = dssv[b + 1];
            dssv[b + 1] = tam;
        }
    }
}

// ===== Bước 3: Lọc theo tham số ?min= (nếu có) =====
var min = parseInt(msg.req.query.min);
if (!isNaN(min)) {
    dssv = dssv.filter(function (sv) {
        return sv.money >= min;
    });
}

// ===== Bước 4: Tạo JSON phản hồi theo đúng định dạng yêu cầu =====
msg.payload = {
    ok: 1,
    msg: "thành công",
    dssv: dssv
};
msg.statusCode = 200;
msg.headers = {
    "Content-Type": "application/json; charset=utf-8"
};

return msg;
```

- Nhấn **Done**.

<img width="1917" height="1078" alt="image" src="images/image_051.png" />

Dán mã xử lý thuật toán học bổng vào node function

---

## Bước 4: Thêm node `http response`

- Từ nhóm **network**, kéo node **http response** thả vào vùng làm việc.

- Nối đầu ra của node `function` vào đầu vào của `http response`.

- Nhấp đúp vào `http response`, để trống **Status code** và **Headers** (đã được thiết lập trong node function) → **Done**.

- (Tùy chọn) Thêm node **debug** nối từ `function` để quan sát dữ liệu.

- Nhấn nút **Deploy** màu đỏ ở góc trên bên phải để triển khai flow.

<img width="1917" height="1078" alt="image" src="images/image_052.png" />

Thêm node http response và nối hoàn chỉnh flow

<img width="1917" height="1078" alt="image" src="images/image_053.png" />

Deploy flow thành công trên Node-RED

---

## Bước 5: Kiểm tra API trực tiếp trên Node-RED (chưa qua Nginx)

Trong máy ảo Ubuntu:

```bash
curl -s http://localhost:1880/api/tacke
```

```bash
curl -s http://localhost:1880/api/tacke | python3 -m json.tool
```

```bash
curl -s "http://localhost:1880/api/tacke?min=2000000" | python3 -m json.tool
```



<img width="1917" height="1078" alt="image" src="images/image_054.png" />

Gọi API trực tiếp tới Node-RED bằng curl

<img width="1917" height="1078" alt="image" src="images/image_055.png" />

Kết quả JSON định dạng đẹp từ API Node-RED

<img width="1917" height="1078" alt="image" src="images/image_056.png" />

Kết quả API khi lọc tham số min

---

## Bước 6: Cấu hình Nginx định tuyến API (location + proxy_pass)

Mở lại file cấu hình Nginx:

```bash
cd ~/BTL_Web_TranDangDuy

nano nginx/conf.d/default.conf
```

Cập nhật khối `server` của **web2**, thêm `location /api/` dùng `proxy_pass` tới dịch vụ `nodered`. Nội dung đầy đủ của file:

```nginx

# ===== Virtual Host 2: web2.dangduyk59kmt.click (kèm Reverse Proxy tới Node-RED) =====
server {
    listen 80;
    server_name web2.dangduyk59kmt.click;

    root /usr/share/nginx/html/web2;
    index index.html;

    access_log /var/log/nginx/web2.access.log;
    error_log  /var/log/nginx/web2.error.log;

    location / {
        try_files $uri $uri/ =404;
    }

    # Định tuyến mọi yêu cầu /api/... tới dịch vụ Node-RED
    location /api/ {
        proxy_pass http://nodered:1880/api/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $http_x_forwarded_proto;
    }
}
```

Giải thích:

- Trình duyệt chỉ gọi tới cùng một tên miền `web2.dangduyk59kmt.click` (đường dẫn tương đối `/api/tacke`), nên **không gặp lỗi CORS** vì cùng nguồn gốc (same-origin).

- Toàn bộ kết nối đi qua HTTPS của Cloudflare, Nginx chuyển tiếp nội bộ sang Node-RED bằng HTTP trong mạng Docker, nên **không gặp lỗi Mixed Content** vì trình duyệt không gọi trực tiếp địa chỉ `http://` nào.

Kiểm tra cú pháp và nạp lại cấu hình Nginx:

```bash
docker exec nginx nginx -t
```

```bash
docker exec nginx nginx -s reload
```

```bash
docker compose restart nginx
```

<img width="1917" height="1078" alt="image" src="images/image_057.png" />

Cập nhật location api và proxy_pass trong cấu hình Nginx

<img width="1917" height="1078" alt="image" src="images/image_058.png" />

Kiểm tra cú pháp Nginx hợp lệ bằng nginx -t

<img width="1917" height="1078" alt="image" src="images/image_059.png" />

Nạp lại cấu hình Nginx thành công

Kiểm tra API qua Nginx trong máy ảo:

```bash
curl -s -H "Host: web2.dangduyk59kmt.click" http://localhost/api/tacke | python3 -m json.tool
```

<img width="1917" height="1078" alt="image" src="images/image_060.png" />

Gọi API thông qua Nginx reverse proxy trong máy ảo

---

## Bước 7: Lập trình Frontend gọi API bằng fetch và hiển thị kết quả

Thay thế file `web2/index.html` bằng phiên bản có tích hợp JavaScript:

```bash
nano web2/index.html
```

```html
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Website 2 - Trần Đăng Duy - K235480106012</title>
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; }
        body {
            font-family: Arial, Helvetica, sans-serif;
            background: linear-gradient(135deg, #134e5e, #71b280);
            min-height: 100vh;
            padding: 30px 15px;
            color: #333;
        }
        .container {
            background: #fff;
            max-width: 760px;
            margin: 0 auto;
            padding: 32px;
            border-radius: 14px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
        }
        h1 { text-align: center; color: #134e5e; margin-bottom: 6px; }
        h2 { text-align: center; color: #2f7d5b; font-size: 18px; margin-bottom: 20px; }
        .info { width: 100%; border-collapse: collapse; margin-bottom: 24px; }
        .info td { padding: 9px 8px; border-bottom: 1px solid #e5e5e5; }
        .info td:first-child { font-weight: bold; width: 35%; color: #134e5e; }
        .toolbar { display: flex; gap: 10px; flex-wrap: wrap; align-items: center; margin-bottom: 16px; }
        select, button {
            padding: 10px 16px; font-size: 15px; border-radius: 6px; border: 1px solid #aaa;
        }
        button { background: #2f7d5b; color: #fff; border: none; cursor: pointer; }
        button:hover { background: #134e5e; }
        #status { margin-bottom: 12px; font-weight: bold; }
        .ok { color: #1a7f37; }
        .err { color: #c62828; }
        table.data { width: 100%; border-collapse: collapse; }
        table.data th, table.data td { padding: 10px; border: 1px solid #ddd; text-align: left; }
        table.data th { background: #134e5e; color: #fff; }
        table.data tr:nth-child(even) { background: #f3f8f5; }
        td.money { text-align: right; }
        pre {
            margin-top: 20px; background: #1e1e1e; color: #9cdcfe;
            padding: 14px; border-radius: 8px; overflow-x: auto; font-size: 13px;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>WEBSITE 2 - GỌI API NODE-RED</h1>
        <h2>BÀI TẬP LỚN - LẬP TRÌNH WEB</h2>

        <table class="info">
            <tr><td>Họ và tên</td><td>Trần Đăng Duy</td></tr>
            <tr><td>Mã sinh viên</td><td>K235480106012</td></tr>
            <tr><td>Lớp</td><td>K59.KTP</td></tr>
            <tr><td>Tên học phần</td><td>Lập trình web</td></tr>
            <tr><td>Endpoint API</td><td>/api/tacke</td></tr>
        </table>

        <div class="toolbar">
            <label for="min">Lọc học bổng tối thiểu:</label>
            <select id="min">
                <option value="">Tất cả</option>
                <option value="1000000">Từ 1.000.000 đ</option>
                <option value="2000000">Từ 2.000.000 đ</option>
                <option value="3000000">Từ 3.000.000 đ</option>
            </select>
            <button id="btnLoad">Gọi API và hiển thị</button>
        </div>

        <div id="status"></div>

        <table class="data" id="tblData" style="display:none;">
            <thead>
                <tr><th>STT</th><th>Họ và tên</th><th>Học bổng (VNĐ)</th></tr>
            </thead>
            <tbody id="tbody"></tbody>
        </table>

        <pre id="raw" style="display:none;"></pre>
    </div>

    <script>
        const btnLoad = document.getElementById('btnLoad');
        const selMin  = document.getElementById('min');
        const statusEl = document.getElementById('status');
        const tbl = document.getElementById('tblData');
        const tbody = document.getElementById('tbody');
        const raw = document.getElementById('raw');

        async function loadData() {
            statusEl.className = '';
            statusEl.textContent = 'Đang gọi API...';

            // Đường dẫn tương đối -> cùng nguồn gốc (same-origin), không bị CORS / Mixed Content
            let url = '/api/tacke';
            if (selMin.value !== '') {
                url += '?min=' + encodeURIComponent(selMin.value);
            }

            try {
                const res = await fetch(url);
                if (!res.ok) {
                    throw new Error('HTTP ' + res.status);
                }
                const data = await res.json();

                if (data.ok !== 1) {
                    throw new Error('API trả về ok = ' + data.ok);
                }

                statusEl.className = 'ok';
                statusEl.textContent = 'Kết quả: ' + data.msg + ' (' + data.dssv.length + ' sinh viên)';

                tbody.innerHTML = '';
                data.dssv.forEach(function (sv, index) {
                    const tr = document.createElement('tr');
                    tr.innerHTML =
                        '<td>' + (index + 1) + '</td>' +
                        '<td>' + sv.name + '</td>' +
                        '<td class="money">' + Number(sv.money).toLocaleString('vi-VN') + '</td>';
                    tbody.appendChild(tr);
                });
                tbl.style.display = 'table';

                raw.style.display = 'block';
                raw.textContent = JSON.stringify(data, null, 2);
            } catch (err) {
                statusEl.className = 'err';
                statusEl.textContent = 'Lỗi khi gọi API: ' + err.message;
                tbl.style.display = 'none';
                raw.style.display = 'none';
            }
        }

        btnLoad.addEventListener('click', loadData);
        window.addEventListener('DOMContentLoaded', loadData);
    </script>
</body>
</html>
```

Vì thư mục `web2` được mount trực tiếp vào container Nginx nên chỉ cần tải lại trang, không cần khởi động lại container.

<img width="1917" height="1078" alt="image" src="images/image_061.png" />

Soạn mã nguồn HTML và JavaScript fetch cho Website 2

---

## Bước 8: Kiểm tra kết quả vận hành qua tên miền thật

**8.1. Kiểm tra bằng trình duyệt** (chụp toàn màn hình hiển thị thanh địa chỉ, thanh tác vụ và ngày giờ):

- Truy cập trực tiếp endpoint: `https://web2.dangduyk59kmt.click/api/tacke`

- Truy cập giao diện Website 2: `https://web2.dangduyk59kmt.click`

- Nhấn nút **Gọi API và hiển thị**, thử chọn các mức lọc khác nhau.

<img width="1917" height="1078" alt="image" src="images/image_062.png" />

Truy cập endpoint API qua tên miền thật hiển thị JSON

<img width="1917" height="1078" alt="image" src="images/image_063.png" />

Website 2 hiển thị bảng dữ liệu lấy từ API

<img width="1917" height="1078" alt="image" src="images/image_064.png" />

Website 2 khi lọc học bổng từ 2.000.000 đồng

**8.2. Kiểm tra không có lỗi CORS / Mixed Content:** Nhấn `F12` mở **Developer Tools** → tab **Console** (không có lỗi đỏ) và tab **Network** (request `tacke` trạng thái `200`).

<img width="1915" height="1077" alt="image" src="images/image_065.png" />

Tab Console không có lỗi CORS hay Mixed Content



**8.3. Kiểm tra bằng CMD trên Windows:**

```cmd
curl https://web2.dangduyk59kmt.click/api/tacke
```

```cmd
curl "https://web2.dangduyk59kmt.click/api/tacke?min=3000000"
```

```cmd
date /t & time /t
```

<img width="1917" height="1078" alt="image" src="images/image_066.png" />

Gọi API qua tên miền thật bằng curl trong CMD

**8.4. Kiểm tra toàn bộ container và Tunnel đang hoạt động:**

```bash
docker compose ps
```

<img width="1917" height="1078" alt="image" src="images/image_067.png" />

Toàn bộ container đang chạy ổn định sau khi hoàn thành Bài tập 2

<img width="1917" height="1078" alt="image" src="images/image_068.png" />

Tunnel ở trạng thái Healthy trên Cloudflare

---

## TỔNG KẾT VÀ BÀI HỌC KINH NGHIỆM (BÀI TẬP 2)

**Kết quả đạt được:**

- Xây dựng thành công RESTful API bằng Node-RED với flow `http in` → `function` → `http response`, trả về JSON đúng định dạng `{"ok": 1, "msg": "thành công", "dssv": [...]}`.

- Thiết kế thuật toán tính học bổng, sắp xếp nổi bọt và lọc theo tham số truy vấn.

- Cấu hình Nginx `location /api/` với `proxy_pass` để định tuyến yêu cầu tới Node-RED.

- Website 2 gọi API bằng `fetch` và hiển thị dữ liệu dạng bảng trực quan, truy cập được công khai qua tên miền thật.

**Các lỗi kỹ thuật đã gặp, cách khắc phục và kiến thức rút ra:**

- **Gọi `/api/tacke` trả về `404 Not Found` hoặc `Cannot GET /api/tacke`:**

  - Nguyên nhân: chưa nhấn **Deploy** trên Node-RED hoặc nhập sai URL ở node `http in` (thiếu dấu `/` đầu).

  - Khắc phục: kiểm tra lại URL là `/api/tacke`, method `GET` và nhấn Deploy.

  - Bài học: mọi thay đổi trong Node-RED chỉ có hiệu lực sau khi Deploy.

- **API trả về `502 Bad Gateway` khi gọi qua Nginx:**

  - Nguyên nhân: Nginx không phân giải được tên `nodered` hoặc container Node-RED chưa chạy.

  - Khắc phục: kiểm tra `docker compose ps`, đảm bảo Nginx và Node-RED nằm cùng mạng Compose và dùng đúng `proxy_pass http://nodered:1880/api/;`.

  - Bài học: trong mạng Docker dùng tên dịch vụ thay cho địa chỉ IP hoặc `localhost`.

- **Trình duyệt báo lỗi CORS khi thử gọi API bằng địa chỉ khác (ví dụ `http://IP:1880/api/tacke`):**

  - Nguyên nhân: website ở tên miền `web2...` nhưng API ở nguồn gốc khác (khác tên miền/cổng/giao thức).

  - Khắc phục: gọi bằng đường dẫn tương đối `/api/tacke` và cho Nginx proxy nội bộ, giúp trình duyệt chỉ làm việc với một nguồn gốc duy nhất.

  - Bài học: reverse proxy là giải pháp gọn để tránh CORS mà không cần mở rộng quyền cross-origin.

- **Lỗi Mixed Content (trang HTTPS gọi tài nguyên HTTP):**

  - Nguyên nhân: nhúng địa chỉ `http://...` cứng vào JavaScript trong khi trang chạy trên HTTPS.

  - Khắc phục: dùng đường dẫn tương đối `/api/tacke` để trình duyệt tự dùng cùng giao thức HTTPS.

  - Bài học: không viết cứng giao thức và tên miền trong mã nguồn frontend.

- **Tiếng Việt trong JSON bị lỗi font:**

  - Nguyên nhân: thiếu khai báo encoding.

  - Khắc phục: đặt header `Content-Type: application/json; charset=utf-8` trong node `function`, và khai báo `<meta charset="UTF-8">` trong HTML.

  - Bài học: luôn thống nhất UTF-8 từ backend đến frontend.

**Kiến thức rút ra:**

- Hiểu và vận dụng mô hình Client – Reverse Proxy – Backend API trong thực tế.

- Biết cách xây dựng API nhanh bằng Node-RED và tích hợp với giao diện web bằng `fetch`.

- Hiểu rõ nguyên nhân và cách tránh lỗi CORS, Mixed Content.

"# WEB" 
"# git_check"  git init git add . git commit -m "first commit" git branch -M main git remote add origin https://github.com/kurakura25/git_check.git git push -u origin 
"# git_check" 
"# BTWEB" 
