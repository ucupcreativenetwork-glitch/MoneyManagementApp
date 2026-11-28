# Catatan Uang (Android)

Aplikasi pencatat keuangan: pengeluaran, anggaran, utang piutang, tabungan, laporan, dan saran. APK dibangun otomatis oleh GitHub Actions, tanpa Android Studio.

## Cara membuat APK
1. Buat repositori baru di GitHub, lalu unggah semua isi folder ini (termasuk folder `.github`).
   Lewat terminal: `git init && git add . && git commit -m "awal" && git branch -M main && git remote add origin URL_REPO && git push -u origin main`
2. Buka tab **Actions**, pilih **Build APK**. Build berjalan otomatis setiap push (atau klik **Run workflow**). Tunggu sekitar 5 sampai 10 menit.
3. Buka build yang selesai, unduh **catatan-uang-apk** di bagian Artifacts, ekstrak, lalu ambil `app-debug.apk`.
4. Kirim ke HP, buka, dan izinkan pemasangan dari sumber tidak dikenal.

## Rilis dan pembaruan
- Edit `www/index.html`, lalu push: APK baru dibuat otomatis.
- Untuk APK di halaman Releases, buat tag: `git tag v1.0.0 && git push origin v1.0.0`.
- Ikon dibuat dari folder `assets/` (ganti gambarnya jika ingin ikon sendiri, ukuran 1024x1024).

## Catatan
- APK ini bertanda tangan debug, cukup untuk pemakaian pribadi. Untuk Play Store diperlukan signing release.
- Data tersimpan di dalam aplikasi. Unduh cadangan di menu Laporan secara berkala.
