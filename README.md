# Jelajah AR

Panduan wisata berbasis lokasi untuk demo MARS di Yogyakarta. Dibuat sebagai satu halaman HTML dengan CSS dan JavaScript biasa, A-Frame, dan AR.js.

## Fitur

- Kamera belakang sebagai latar AR dengan label tempat berdasarkan GPS dan arah perangkat.
- Lokasi bawaan: Tugu Jogja, dan Malioboro.
- Daftar dan label AR hanya menampilkan tempat dalam radius 20 meter dari posisi GPS.
- Dalam radius 10 meter, label ringkas berganti menjadi satu kartu AR 3D berisi informasi lokasi; daftar dapat dibuka melalui tombol toggle.
- Jarak dan akurasi GPS yang diperbarui saat posisi berubah.
- Daftar lokasi dan kartu informasi.
- Form untuk menambahkan lokasi, mengisi koordinat dari GPS, serta menyimpan lokasi tambahan di `localStorage` browser.

## Menjalankan

Buka `index.html` melalui server lokal, misalnya:

```powershell
python -m http.server 8000
```

Kemudian buka `http://localhost:8000` di browser. Kamera dan lokasi memerlukan konteks aman: `localhost` saat pengembangan atau HTTPS saat diakses dari ponsel. Untuk demo lapangan, gunakan Chrome Android atau Safari iPhone dan izinkan kamera, lokasi, serta sensor arah.

Lokasi yang ditambahkan hanya tersimpan di browser/perangkat tersebut; tidak ada server aplikasi atau sinkronisasi antarperangkat. GPS dalam ruangan bisa kurang akurat, jadi label AR paling baik diuji di area terbuka.

## Koordinat

Koordinat awal menggunakan OpenStreetMap:

| Tempat     |   Latitude |   Longitude |
| ---------- | ---------: | ----------: |
| Tugu Jogja | -7.7829099 | 110.3670713 |
| Malioboro  | -7.7952921 | 110.3657274 |

Peta dan data OpenStreetMap © [kontributor OpenStreetMap](https://www.openstreetmap.org/copyright), tersedia di bawah lisensi ODbL. Periksa kembali titik kampus dan lakukan uji lapangan sebelum demo.

## Publikasi

Repositori ini dapat dipublikasikan sebagai situs statis melalui GitHub Pages. Aktifkan Pages dari branch `main`; GitHub Pages menyediakan HTTPS untuk izin kamera dan lokasi.
