# E-Agenda Perpustakaan

Sistem E-Agenda Pimpinan Berbasis Web untuk pengelolaan agenda pimpinan dan kegiatan instansi pada Dinas Perpustakaan dan Kearsipan Kabupaten Tegal.

## Deskripsi

E-Agenda Perpustakaan merupakan sistem informasi berbasis web yang dikembangkan untuk membantu pengelolaan agenda pimpinan, kegiatan instansi, data pegawai, notifikasi, serta laporan secara terintegrasi.

Sistem ini dibangun sebagai implementasi digitalisasi administrasi guna meningkatkan efektivitas, efisiensi, dan kemudahan dalam pengelolaan informasi kegiatan di lingkungan perpustakaan.

## Fitur Utama

### Login Multi Role
- Admin
- Operator
- Pimpinan
- Karyawan

### Manajemen User
- Tambah akun pengguna
- Edit akun pengguna
- Hapus akun pengguna
- Pengaturan hak akses berdasarkan role

### Data Pegawai
- Tambah data pegawai
- Edit data pegawai
- Hapus data pegawai
- Pencarian data pegawai

### Agenda Pimpinan
- Tambah agenda
- Edit agenda
- Hapus agenda
- Kalender agenda
- Penanggung jawab kegiatan

### Kegiatan Instansi
- Tambah kegiatan
- Edit kegiatan
- Hapus kegiatan
- Kalender kegiatan

### Notifikasi Internal
- Notifikasi agenda baru
- Notifikasi penugasan pegawai
- Status dibaca dan belum dibaca

### Laporan
- Laporan Agenda Pimpinan
- Laporan Kegiatan Instansi
- Export PDF
- Export Excel

### Profil Pengguna
- Ubah profil
- Upload foto profil
- Ubah password

## Teknologi yang Digunakan

- PHP Native
- MySQL / MariaDB
- Bootstrap
- JavaScript
- HTML5
- CSS3
- XAMPP

## Struktur Role

### Admin
- Mengelola user
- Melihat agenda pimpinan
- Melihat kegiatan instansi
- Mengakses laporan

### Operator
- Mengelola data pegawai
- Mengelola agenda pimpinan
- Mengelola kegiatan instansi
- Mengelola laporan

### Pimpinan
- Monitoring agenda pimpinan
- Monitoring kegiatan instansi
- Menerima notifikasi

### Karyawan
- Melihat agenda yang ditugaskan
- Menerima notifikasi
- Mengelola profil pribadi

## Database

Nama database:

```sql
e_agenda_perpustakaan
```

Tabel utama:

- user
- pegawai
- agenda
- kegiatan_instansi
- notifikasi

## Instalasi

### 1. Clone Repository

```bash
git clone https://github.com/username/e-agenda-perpustakaan.git
```

### 2. Pindahkan Project

Salin folder project ke:

```text
xampp/htdocs/
```

### 3. Import Database

- Buka phpMyAdmin
- Buat database:

```sql
e_agenda_perpustakaan
```

- Import file database `.sql`

### 4. Jalankan XAMPP

Aktifkan:

- Apache
- MySQL

### 5. Akses Sistem

```text
http://localhost/e-agenda-perpustakaan
```

## Tujuan Pengembangan

Sistem ini dikembangkan untuk:

- Mempermudah pengelolaan agenda pimpinan
- Mempermudah pengelolaan kegiatan instansi
- Meningkatkan penyampaian informasi melalui notifikasi internal
- Mempermudah pembuatan laporan
- Mendukung digitalisasi administrasi perpustakaan

## Author

**Tiara Aulia Maharani**

Program Studi Teknik Informatika  
UNIVERSITAS HARKAT NEGERI

## Lisensi

Project ini dibuat untuk keperluan Praktik Kerja Lapangan (PKL) dan pengembangan sistem informasi pada lingkungan perpustakaan.
