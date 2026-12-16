# My Financial Universe V1.1

Website statis untuk GitHub Pages. Tidak ada server/database aplikasi. Data keuangan tersimpan di `localStorage` pada browser dan origin URL yang dipakai.

## Publikasi GitHub Pages
1. Buat repository GitHub baru, misalnya `my-financial-universe`.
2. Upload **isi folder** ini (`index.html`, `favicon.svg`, `manifest.webmanifest`, `.nojekyll`) ke root branch `main`.
3. Di Settings > Pages, pilih Deploy from a branch, branch `main`, folder `/(root)`, lalu Save.
4. Buka URL yang ditampilkan GitHub Pages.
5. Di Chrome Android: menu tiga titik > Tambahkan ke layar utama > Buat pintasan.

## Penting
- Jangan upload backup JSON atau informasi keuangan ke GitHub. Hanya upload file aplikasi.
- Gunakan satu URL yang konsisten. Local Storage tidak pindah otomatis dari file HTML, preview Copilot, atau domain berbeda.
- Sebelum berpindah, export backup dari V1 jika datanya masih bisa diakses, lalu restore pada website baru.
- Simpan backup terenkripsi secara berkala. Password backup tidak dapat dipulihkan.
- GitHub Pages meng-host kode publik, bukan data keuangan. Browser/ekstensi yang mengakses perangkat masih dapat membaca localStorage.
- V1.1 belum mendukung simulasi konsolidasi penuh, recurring transaction automation, dan bilingual penuh.
- Website ini tidak menyediakan offline caching/service worker. Membutuhkan koneksi untuk memuat halaman pertama kali.
