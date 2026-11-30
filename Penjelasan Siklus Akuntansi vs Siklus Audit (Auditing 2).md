# Analisis Perbandingan Siklus Akuntansi dan Siklus Audit (Mata Kuliah Auditing 2)

Gambar di atas mengilustrasikan perbedaan mendasar mengenai **arah alur proses** dan **metodologi pengujian** antara akuntansi (penyusunan laporan) dan auditing (pemeriksaan laporan). Dalam mata kuliah **Auditing 2**, konsep ini merupakan fondasi utama sebelum auditor melakukan pengujian substantif (*substantive testing*) dan pengujian pengendalian (*test of controls*) pada berbagai siklus transaksi (seperti siklus penjualan, pembelian, persediaan, dll.).

---

## 1. Siklus Akuntansi (*Accounting Cycle*) — Alur Maju (*Forward*)

Siklus akuntansi adalah proses pencatatan transaksi keuangan perusahaan dari awal hingga menghasilkan laporan keuangan. Alurnya berjalan **maju ke depan** (*from source to financial statements*):

1. **Dokumen Sumber (*Source Documents*):** Proses dimulai ketika terjadi transaksi bisnis yang dibuktikan dengan dokumen fisik maupun elektronik (contoh: faktur penjualan, kuitansi, *bill of lading*, bukti kas keluar).
2. **Jurnal (*Journals*):** Transaksi dari dokumen tersebut dicatat secara kronologis ke dalam jurnal (Jurnal Umum maupun Jurnal Khusus seperti Jurnal Penjualan, Jurnal Penerimaan Kas).
3. **Buku Besar (*General Ledger*) & Buku Pembantu (*Subsidiary Ledger*):** 
   * Dari jurnal, transaksi di-*posting* ke **Buku Besar** untuk mengelompokkan akun-akun sejenis (misal: total Piutang Usaha).
   * Secara paralel, transaksi juga dicatat ke **Buku Pembantu** untuk merinci saldo buku besar (misal: rincian piutang per masing-masing pelanggan).
4. **Laporan Keuangan (*Financial Statements*):** Saldo akhir dari Buku Besar diringkas dan disusun menjadi Laporan Keuangan (Laporan Posisi Keuangan, Laporan Laba Rugi, dll.).

---

## 2. Siklus Audit (*Audit Cycle*) — Alur Mundur (*Backward*)

Berbeda dengan akuntan yang menyusun laporan dari nol, auditor memulai tugasnya ketika Laporan Keuangan sudah jadi. Oleh karena itu, siklus audit berjalan **mundur ke belakang** (*from financial statements to source documents*) untuk memverifikasi kewajaran laporan tersebut:

1. **Laporan Keuangan:** Auditor menerima laporan keuangan dari manajemen dan memecahnya menjadi saldo-saldo akun yang akan diperiksa.
2. **Buku Besar (*General Ledger*):** Auditor mencocokkan angka di Laporan Keuangan dengan saldo akhir yang tertera di Buku Besar.
3. **Buku Pembantu (*Subsidiary Ledger*):** Auditor memastikan total rincian pada Buku Pembantu sama dengan saldo kontrol di Buku Besar (rekonsiliasi).
4. **Jurnal (*Journals*):** Auditor menelusuri mutasi pada Buku Besar/Pembantu kembali ke pencatatan awalnya di Jurnal.
5. **Dokumen Sumber:** Sebagai langkah pembuktian akhir (*vouching*), auditor memeriksa dokumen pendukung asli untuk memastikan bahwa transaksi yang dicatat di jurnal benar-benar terjadi dan sah.

---

## 3. Relevansi dalam Mata Kuliah Auditing 2 (Arah Pengujian Audit)

Dalam praktik **Auditing 2**, pemahaman terhadap dua arah alur pada gambar di atas sangat menentukan teknik prosedur audit yang digunakan untuk menguji **Asersi Manajemen** (*Management Assertions*):

### A. *Vouching* (Mengikuti Siklus Audit / Alur Mundur)
* **Arah:** Dari catatan akuntansi (Laporan Keuangan / Buku Besar / Jurnal) $\rightarrow$ menuju ke **Dokumen Sumber**.
* **Tujuan:** Menguji asersi **Keterjadian (*Occurrence*)** atau **Keberadaan (*Existence*)**.
* **Logika Audit:** Auditor ingin memastikan bahwa angka penjualan atau aset yang dilaporkan di Laporan Keuangan bukanlah angka fiktif, melainkan benar-benar didukung oleh dokumen transaksi yang sah. Jika salah saji ditemukan di sini, biasanya mengindikasikan **lebih saji (*overstatement*)**.

### B. *Tracing* (Mengikuti Siklus Akuntansi / Alur Maju)
* **Arah:** Dari **Dokumen Sumber** $\rightarrow$ menuju ke catatan akuntansi (Jurnal / Buku Besar / Laporan Keuangan).
* **Tujuan:** Menguji asersi **Kelengkapan (*Completeness*)**.
* **Logika Audit:** Auditor mengambil sampel dokumen transaksi (misalnya surat jalan pengiriman barang) lalu melacaknya ke jurnal dan buku besar untuk memastikan tidak ada transaksi yang terlewat atau sengaja tidak dicatat. Jika salah saji ditemukan di sini, biasanya mengindikasikan **kurang saji (*understatement*)**.

---

## Ringkasan Perbedaan

| Aspek | Siklus Akuntansi | Siklus Audit |
| :--- | :--- | :--- |
| **Titik Awal** | Dokumen Transaksi | Laporan Keuangan |
| **Titik Akhir** | Laporan Keuangan | Dokumen Transaksi |
| **Sifat Alur** | Konstruktif (Membangun/Menyusun) | Analitis & Verifikatif (Membuktikan) |
| **Teknik Audit Terkait** | *Tracing* (Uji Kelengkapan) | *Vouching* (Uji Keterjadian/Keberadaan) |