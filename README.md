# Analisis Penjualan Cokelat (Januari–Agustus 2022)

## Tujuan
Melihat tren penjualan serta performa negara, produk, dan tim sales.

## Data
1.094 transaksi, 6 negara, 22 produk, 25 sales.
Kolom: Sales Person, Country, Product, Date, Amount, Boxes Shipped.

## Temuan Utama
- Total penjualan $6.183.625 dari 177.007 boks.
- Penjualan bulanan tertinggi di Januari ($896.105), terendah di April ($674.051).
- Australia memimpin dengan $1.137.367 (sekitar 18% dari total).
- Smooth Sliky Salty terbesar dari sisi nilai ($349.692).
- 50% Dark Bites terbanyak dari sisi boks (9.792).
- Sales dengan nilai tertinggi: Ches Bonnell ($320.901).

![Tren bulanan](images/tren_bulanan.png)
![Top negara](images/top_country.png)
![Top produk](images/top_product.png)
![Top sales](images/top_sales_person.png)

## Rekomendasi
- Telusuri penyebab turunnya penjualan setelah Januari.
- Pelajari produk dan pendekatan yang berhasil di Australia.
- Periksa transaksi dengan nilai per boks ekstrem sebelum data dipakai untuk keputusan.

## Keterbatasan
- Data hanya 8 bulan, sehingga pola musiman belum bisa disimpulkan.
- Tidak ada data biaya, sehingga profit tidak bisa dihitung.
- Nilai per boks sangat bervariasi dan hampir tidak berkaitan dengan jumlah boks.

## Cara Menjalankan
1. Buat dan aktifkan virtual environment.
2. `pip install -r requirements.txt`
3. Jalankan `jupyter lab`, lalu buka `01_cleaning.ipynb` dan `02_analysis.ipynb` secara berurutan.