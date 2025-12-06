# News Portal API

API CRUD sederhana untuk portal berita menggunakan Laravel 12.

## Struktur Database (4 Tabel)

1. **users** - Menyimpan data pengguna
2. **news** - Menyimpan data berita
3. **comments** - Menyimpan komentar pada berita
4. **personal_access_tokens** - Menyimpan token autentikasi (Laravel Sanctum)

## Fitur

- Register & Login
- Upload Berita (dengan gambar)
- Edit & Delete Berita
- Komentar pada Berita
- Delete Komentar
- Autentikasi menggunakan Laravel Sanctum

## Setup

1. **Buat Database di XAMPP**
   ```sql
   CREATE DATABASE news_portal;
   ```

2. **Konfigurasi .env**
   ```
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=news_portal
   DB_USERNAME=root
   DB_PASSWORD=
   ```

3. **Install Dependencies & Migrate**
   ```bash
   composer install
   php artisan key:generate
   php artisan migrate
   php artisan storage:link
   ```

4. **Jalankan Server**
   ```bash
   php artisan serve
   ```

## API Endpoints

### Authentication

**Register**
```
POST /api/register
Body: {
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

**Login**
```
POST /api/login
Body: {
  "email": "john@example.com",
  "password": "password123"
}
```

**Logout**
```
POST /api/logout
Headers: Authorization: Bearer {token}
```

### News (Berita)

**Get All News**
```
GET /api/news
Headers: Authorization: Bearer {token}
```

**Get Single News**
```
GET /api/news/{id}
Headers: Authorization: Bearer {token}
```

**Create News**
```
POST /api/news
Headers: Authorization: Bearer {token}
Content-Type: multipart/form-data
Body: {
  "title": "Judul Berita",
  "content": "Isi berita...",
  "image": (file)
}
```

**Update News**
```
PUT/PATCH /api/news/{id}
Headers: Authorization: Bearer {token}
Body: {
  "title": "Judul Baru",
  "content": "Isi baru..."
}
```

**Delete News**
```
DELETE /api/news/{id}
Headers: Authorization: Bearer {token}
```

### Comments (Komentar)

**Create Comment**
```
POST /api/comments
Headers: Authorization: Bearer {token}
Body: {
  "news_id": 1,
  "content": "Komentar saya..."
}
```

**Delete Comment**
```
DELETE /api/comments/{id}
Headers: Authorization: Bearer {token}
```

## Testing dengan Postman

1. Register user baru
2. Login untuk mendapatkan token
3. Gunakan token di header `Authorization: Bearer {token}` untuk endpoint lainnya
4. Test CRUD news dan comments

## Catatan

- Pastikan XAMPP MySQL sudah running
- Gambar berita disimpan di `storage/app/public/news`
- Jalankan `php artisan storage:link` untuk akses gambar
- User hanya bisa edit/delete berita dan komentar miliknya sendiri
