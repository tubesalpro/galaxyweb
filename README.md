# 🌌 Galaxy Love Detection

Web aplikasi interaktif untuk deteksi wajah dan gerakan tangan dengan tema galaksi yang romantis. Menggunakan teknologi AI MediaPipe untuk mendeteksi wajah dan gesture tangan, dengan visualisasi bintang-bintang yang bergerak membentuk pesan cinta.

![Galaxy Theme](https://img.shields.io/badge/Theme-Galaxy-purple)
![AI Powered](https://img.shields.io/badge/AI-MediaPipe-blue)
![License](https://img.shields.io/badge/License-MIT-green)

## ✨ Fitur

### 🎯 Deteksi Interaktif
- **Deteksi Wajah** 😊 - Saat wajah terdeteksi, bintang-bintang akan membentuk tulisan "HAI ❤️"
- **Gesture Peace** ✌️ - Tunjukkan peace sign untuk memunculkan "I LOVE YOU"
- **Lima Jari** 🖐️ - Buka semua jari untuk menampilkan simbol hati yang indah
- **Pointing** 👆 - Tunjuk dengan telunjuk dan bintang-bintang akan mengikuti jarimu!

### 🌟 Visual Effects
- Background galaksi dengan bintang-bintang yang berkelap-kelip
- Animasi bintang yang smooth dan natural
- Transisi halus antar gesture
- Efek dispersing saat tidak ada deteksi
- Preview kamera di pojok kiri atas

## 🚀 Cara Menggunakan

### Instalasi
Tidak perlu instalasi! Cukup buka file HTML di browser.

```bash
# Clone repository
git clone https://github.com/username/galaxy-detection.git

# Masuk ke folder
cd galaxy-detection

# Buka file index.html di browser
# Atau gunakan live server
```

### Penggunaan
1. Buka `index.html` di browser (disarankan Chrome/Edge)
2. Izinkan akses kamera saat diminta
3. Tunjukkan wajah atau gesture tangan:
   - **Wajah** → Tulisan "HAI ❤️"
   - **✌️ Peace** → Tulisan "I LOVE YOU"
   - **🖐️ Lima Jari** → Simbol Love (hati)
   - **👆 Telunjuk** → Bintang mengikuti jari

## 🛠️ Teknologi yang Digunakan

- **HTML5** - Struktur web
- **CSS3** - Styling dan animasi
- **JavaScript** - Logika aplikasi
- **MediaPipe** - AI untuk deteksi wajah dan tangan
  - Face Detection
  - Hand Landmarks
- **Canvas API** - Rendering visual

## 📋 Persyaratan

- Browser modern (Chrome, Edge, Firefox, Safari)
- Webcam/kamera
- Koneksi internet (untuk CDN MediaPipe)

## 🎨 Kustomisasi

### Mengubah Teks Pesan
Edit bagian ini di code:
```javascript
createStarText('HAI ❤️', centerX, centerY);        // Untuk wajah
createStarText('I LOVE YOU', centerX, centerY);    // Untuk peace
```

### Mengubah Kecepatan Bintang
Sesuaikan nilai `speed` di class Star:
```javascript
this.speed = 0.15 + Math.random() * 0.1; // Sesuaikan nilai ini
```

### Mengubah Jumlah Bintang Background
```javascript
for (let i = 0; i < 200; i++) { // Ubah angka 200
    // ... kode bintang
}
```

## 📱 Browser Compatibility

| Browser | Support |
|---------|---------|
| Chrome  | ✅ Recommended |
| Edge    | ✅ Recommended |
| Firefox | ✅ Supported |
| Safari  | ✅ Supported |
| Opera   | ✅ Supported |

## 🐛 Troubleshooting

### Kamera tidak muncul
- Pastikan browser memiliki izin akses kamera
- Check settings browser untuk permission
- Gunakan HTTPS atau localhost

### Gesture tidak terdeteksi
- Pastikan pencahayaan cukup
- Posisikan tangan lebih jelas di depan kamera
- Buat gesture dengan lebih tegas
- Check console (F12) untuk melihat deteksi

### Bintang bergerak lambat
- Close tab/aplikasi lain yang berat
- Refresh halaman
- Gunakan browser yang lebih ringan

## 🤝 Kontribusi

Kontribusi sangat diterima! Silakan:
1. Fork repository ini
2. Buat branch fitur (`git checkout -b feature/AmazingFeature`)
3. Commit perubahan (`git commit -m 'Add some AmazingFeature'`)
4. Push ke branch (`git push origin feature/AmazingFeature`)
5. Buat Pull Request

## 📝 To-Do List

- [ ] Tambah gesture baru (thumbs up, heart hand)
- [ ] Voice detection untuk pesan suara
- [ ] Save screenshot fitur
- [ ] Tema warna yang bisa diganti
- [ ] Mobile responsive improvement
- [ ] Rekam video dengan efek

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

## 👨‍💻 Developer

Dibuat dengan ❤️ untuk orang tersayang

## 🙏 Acknowledgments

- [MediaPipe](https://mediapipe.dev/) - AI framework for face and hand detection
- [Google](https://google.com) - MediaPipe CDN
- Inspiration dari cinta dan teknologi ✨

---

⭐ Jangan lupa kasih star kalau project ini bermanfaat!

💝 Share ke teman-temanmu yang ingin buat surprise romantis!
