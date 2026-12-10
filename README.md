# Cisco Packet Tracer PKL Project

Dokumentasi topologi dan konfigurasi jaringan menggunakan Cisco Packet Tracer selama kegiatan Praktik Kerja Lapangan (PKL).

> **Status Pengerjaan:** Sebagian konfigurasi masih dalam tahap pengembangan dan penyempurnaan lanjutan. File `.pkt` dan dokumentasi ini akan diperbarui secara berkala.

## Daftar File Proyek

1. **`latihan soal.pkt`**
   - **Gambaran Topologi:** Area ISP dengan beberapa server (`Server0`, `Server1`, `Server2`) dan `Multilayer Switch0`, terhubung ke beberapa router (`Router1`, `Router2`, `kantor_A`, `Router3`, `Router5`, `Router6`, `Router8`, `Router10`), switch (`Switch0`, `Switch2`, `Switch3`), `AccessPoint0`, serta perangkat *end-device* PC[cite: 4].
   - **Catatan Konfigurasi:** Sudah memiliki konfigurasi dasar/lanjutan beserta layanan server; masih ada bagian topologi/konfigurasi yang belum selesai.

2. **`pycial.pkt`**
   - **Gambaran Topologi:** Topologi jaringan multi-router (`ISP`, `router a`, `router b`, `router c`) dengan `Multilayer Switch0` dan `Multilayer Switch1`, terhubung ke segmen switch (`LAB_KOMPUTER`, `LAB_JARINGAN`, `RUANG_GURU`, `LAB_MULTIMEDIA`, `LAB_RPL`, `PERPUS`), `Access Point0`, serta beberapa perangkat nirkabel/PC (`Laptop0`, `Tablet PC0`, `Smartphone0`, dan beberapa PC)[cite: 5].
   - **Catatan Konfigurasi:** Sudah memiliki konfigurasi jaringan dan perangkat server/layanan; masih terdapat bagian yang belum tuntas dirapikan/dikonfigurasi.

## Alur Update File ke GitHub

Perubahan yang disimpan di Cisco Packet Tracer pada folder lokal **tidak otomatis tersinkronisasi** ke GitHub. Untuk memperbarui proyek di repository:
1. Simpan perubahan file `.pkt` di Cisco Packet Tracer (sebaiknya simpan juga *screenshot* topologi terbaru jika ada perubahan besar).
2. Buka halaman repository `cisco_exsercise` di GitHub.
3. Pilih **Add file** > **Upload files**, lalu unggah file `.pkt` yang sudah di-update dengan nama file yang sama (atau unggah versi terbaru).
4. Isi pesan *commit* (misalnya `Update konfigurasi pada pycial.pkt`) dan klik **Commit changes**.

## Catatan untuk Pembimbing / Penguji PKL
- File `.pkt` dibuka menggunakan aplikasi **Cisco Packet Tracer**.
- Detail skema IP, routing/switching, VLAN, DHCP, atau layanan server dapat disesuaikan/dilengkapi seiring penyelesaian tugas.
