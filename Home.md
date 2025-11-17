Welcome to the utsSTDTIF2_205410171_YOSIASEVANARDIAN wiki!



# 🚀 Teorema CAP dan Model BASE

Teorema CAP dan Model BASE adalah konsep fundamental dalam perancangan sistem terdistribusi modern.

Teorema CAP adalah prinsip fundamental dalam komputasi terdistribusi yang menyatakan bahwa sistem basis data terdistribusi hanya dapat menjamin maksimum dua dari tiga properti berikut pada waktu yang sama:

Consistency (Konsistensi): Semua klien melihat data yang sama pada saat yang sama.

Availability (Ketersediaan): Setiap permintaan menerima respons yang valid (sistem selalu aktif).

Partition Tolerance (Toleransi Partisi): Sistem terus beroperasi meskipun ada kegagalan komunikasi antar node.

## 🏛️ Teorema CAP (Brewer's Theorem)

Teorema CAP menyatakan bahwa sistem basis data terdistribusi hanya dapat menjamin maksimum **dua** dari tiga properti berikut pada waktu yang sama:

1.  **C**onsistency (Konsistensi)
2.  **A**vailability (Ketersediaan)
3.  **P**artition Tolerance (Toleransi Partisi)

### Trade-off CAP

Karena **Toleransi Partisi (P)** wajib ada, sistem harus memilih antara **Konsistensi (C)** dan **Ketersediaan (A)**:

| Pilihan | Prioritas Utama | Korban | Contoh Sistem |
| :---: | :--- | :--- | :--- |
| **CP** | **Konsistensi (C)** | Ketersediaan (A) | MongoDB (ketat), Basis Data Relasional Terdistribusi. |
| **AP** | **Ketersediaan (A)** | Konsistensi Segera (C) | Cassandra, DynamoDB. |

---

## ☁️ Model BASE

Model **BASE** adalah arsitektur yang dirancang untuk sistem yang memilih properti **AP** dari Teorema CAP, memprioritaskan ketersediaan di atas konsistensi segera.

BASE adalah akronim untuk:

1.  **B**asically **A**vailable (Pada Dasarnya Tersedia)
2.  **S**oft state (Keadaan Lunak)
3.  **E**ventual consistency (Konsistensi Akhir)

### 🔗 Keterkaitan CAP dan BASE

> Model **BASE** pada dasarnya adalah implementasi arsitektur yang mewujudkan pilihan **AP** dari Teorema CAP. Ini menerima **Eventual Consistency** sebagai kompromi untuk menjamin ketersediaan tinggi.

---

## 💡 Contoh Implementasi

Sistem kompleks sering membagi beban kerja berdasarkan kebutuhan data:






---

## 2 jelaskan