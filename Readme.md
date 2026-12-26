# Stock Opname & POS — SURYO LABS

Aplikasi web *single-file* (`Stock Opname.html`) untuk pencatatan **stok masuk, stok keluar, stock opname, rekap mingguan, dan kasir (POS)** dalam satu file HTML mandiri tanpa instalasi server atau dependensi build.

- **Versi saat ini:** `v15.17 (26 Des 2026)`
- **File utama:** `Stock Opname.html`
- **Pengembang:** SURYO LABS ([@soerya.09](https://www.instagram.com/soerya.09))
- **Hak cipta:** © 2026 SURYO LABS

---

## Fitur Utama

### 1. Dashboard Ringkasan Inventaris
- Banner ringkasan rata tengah dengan tanggal & zona waktu perangkat/jaringan otomatis (`new Date()`).
- Indikator status sinkronisasi **`Sync: Siap disinkronkan`**.
- Tombol cepat **Update** (`setelah rekap ↑`) untuk unggah data ke GitHub dan **Refresh** (`setelah update ↑`) untuk mengambil data terbaru dari GitHub.
- Tombol pintas **Lihat Stock Opname →**.
- Kartu KPI aktif: **Total Produk**, **Total Stok Masuk**, **Total Stok Keluar**, **Total Stok Akhir**, dan **Stok Menipis / Kosong**.
- Tabel **Ringkasan per Kategori** yang mengikuti urutan kategori kustom.

### 2. POS / Kasir
- Terhubung langsung dengan seluruh daftar produk dan sisa stok akhir real-time.
- Katalog produk ringkas: klik baris produk atau tombol **`+`** untuk menambah ke keranjang, atau klik harga (`Atur harga`) untuk mengubah harga jual.
- Pencarian produk/kode, filter kategori, dan checkbox **`Hide Stock Kosong`** untuk menyembunyikan produk dengan stok `≤ 0`.
- Keranjang kasir lengkap dengan atur qty (`−` / `+` / ketik langsung), diskon (`Rp`), metode bayar (**Tunai**, **QRIS**, **Transfer**), tombol uang cepat (**Uang Pas**, **+10rb**, **+50rb**, **+100rb**), hitung kembalian otomatis, dan catatan pelanggan/meja.
- Checkout otomatis menambahkan jumlah terjual ke **Stok Keluar** pada tanggal transaksi terpilih.
- **Riwayat Transaksi POS**:
  - Lihat dan salin **Struk Transaksi** (default header: `RUMI WAREHOUS` / `PUSAT`, bisa diubah dari Pengaturan atau tombol **Header Struk**).
  - **Edit Struk** (tanggal, metode bayar, catatan, diskon, bayar, qty/harga/hapus item) dengan penyesuaian stok keluar otomatis.
  - **Batal Transaksi** dengan konfirmasi inline (stok otomatis dikembalikan).
  - **Export PDF** laporan transaksi POS (ringkasan KPI, tabel riwayat transaksi, rekap penjualan per produk, dan kolom tanda tangan).

### 3. Manajemen Stok & Periode
- **Stok Masuk & Stok Keluar**: Matriks harian (1–akhir bulan) dengan penanda kolom *hari ini* otomatis dan tombol tambah cepat di modal edit sel.
- **Stock Opname**: Edit stok awal langsung di tabel; stok akhir dihitung otomatis (`Awal + Masuk − Keluar`).
- **Stok Mingguan**: Rekap M1–M5 untuk stok masuk, keluar, atau keduanya.
- **Pengaturan Periode**: Buka bulan/tahun lain, salin daftar produk dengan stok 0, bawa stok akhir ke periode berikutnya (*carry forward*), atau reset ke data bawaan (243 produk & 7 kategori).
- **Pengaturan Kategori**: Tambah, edit nama, hapus (dengan opsi pindahkan produk), geser urutan naik/turun, dan urutkan A–Z.

### 4. Export & Backup
- **Export CSV**: Laporan Stock Opname General, Mingguan Masuk, dan Mingguan Keluar (unduh file `.csv` atau salin teks).
- **Export PDF**: Pratinjau cetak layar penuh (Landscape/Portrait), opsi ringkasan KPI, kolom tanda tangan, *page break* per kategori, dan unduh file HTML standalone.
- **Backup & Restore JSON**: Cadangkan atau pulihkan seluruh kategori, pengaturan, periode, dan riwayat POS.

### 5. Kustomisasi & Pengaturan Aplikasi
- **Judul Aplikasi / Outlet** serta **Header Judul & Subjudul Struk POS**.
- **Warna & Gaya Judul Aplikasi** dalam panel *accordion* buka-tutup dengan 17 preset warna *swatch* minimalis, pemilih warna bebas (*Custom Solid*), efek animasi gradien, efek bayangan judul (*Soft*, *3D Depth*, *Glow*), dan pratinjau langsung.
- **Mode Gelap (Dark Mode)** dan **Kerapatan Tabel** (*Normal* / *Padat*).
- **100 Pilihan Google Fonts** dengan daftar visual (setiap nama font tampil sesuai bentuk font aslinya) dan kolom pencarian font.

---

## Cara Menggunakan

1. Buka file `Stock Opname.html` langsung di browser modern (Chrome, Edge, Safari, atau Firefox).
2. Semua perubahan otomatis tersimpan di penyimpanan lokal browser (`localStorage`).
3. Untuk sinkronisasi lintas perangkat melalui GitHub:
   - Buka **Pengaturan → Database Online (GitHub Sync)**.
   - Isi **Username / Owner GitHub**, **Nama Repository**, **Branch**, **Path File JSON** (default: `stock-opname-data.json`), dan **Personal Access Token (PAT)** dengan izin `Contents (Read & Write)`.
   - Gunakan tombol **Update** di Dashboard setelah selesai rekap untuk mengunggah data ke GitHub, dan tombol **Refresh** di perangkat lain untuk mengambil data terbaru.

> **Catatan keamanan:** Jangan unggah file HTML yang berisi Personal Access Token (PAT) asli ke repository publik. Simpan file pribadi saja atau kosongkan token sebelum membagikan file ke orang lain.

---

## Penyimpanan Lokal (`localStorage`)

| Kunci Penyimpanan | Keterangan |
| --- | --- |
| `stock_opname_YYYY_MM` | Data produk dan matriks stok masuk/keluar per bulan |
| `stock_opname_pos_YYYY_MM` | Riwayat transaksi POS / Kasir per bulan |
| `stock_opname_categories` | Daftar dan urutan kategori kustom |
| `stock_opname_settings` | Pengaturan tampilan, judul, font, tema, kerapatan, dan header struk |
| `stock_opname_github` | Konfigurasi sinkronisasi GitHub API dan status sinkronisasi terakhir |

*Aplikasi otomatis memigrasikan data lama berawalan `Stock_opname_v14_*` ke `stock_opname_*` saat pertama kali dibuka.*

---

## Struktur Tab Navigasi

`Dashboard` → `POS / Kasir` → `Stok Masuk` → `Stok Keluar` → `Stock Opname` → `Stok Mingguan`

---

© 2026 SURYO LABS
