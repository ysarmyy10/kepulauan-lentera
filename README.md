# ✦ Kepulauan Lentera — Penjaga Cahaya Terakhir

Game open world 2D di browser: jelajahi **6 pulau** jalan kaki dan berlayar
dengan perahu, kumpulkan **Kristal Cahaya**, hidupkan **5 menara lentera**,
lawan **penjaga bayangan**, lalu pulang ke Desa Lentera sebelum malam
menelan kepulauan.

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/ysarmyy10/kepulauan-lentera/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/ysarmyy10/kepulauan-lentera/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)

Entry untuk bounty Make.fun **Best Open World Game**
(`best-open-world-game-20261224-0000`):
https://make.fun/bounty/best-open-world-game-20261224-0000

## Tangkapan layar

![Cover — Menara Fajar menyala](screenshots/1-cover.jpg)
![Quest kristal di Pulau Karang](screenshots/2-quest.jpg)
![Peta kepulauan dan rute emas](screenshots/3-map.jpg)
![Kelima menara menyala](screenshots/4-menara-menyala.jpg)

## Cara main

```bash
node serve.ts
# buka http://localhost:8080 di Chrome desktop
```

Atau sajikan folder `game/` dengan server statis apa pun. Game berjalan
sepenuhnya offline: tanpa jaringan, tanpa aset eksternal — semua gambar
digambar prosedural di canvas dan semua suara digenerate dengan WebAudio.

## Alur tugas

1. Bicara dengan **Nenek Sari** di Desa Lentera (tombol `E`).
2. Berlayar ke pulau berikutnya mengikuti **garis rute emas** dan peta.
3. Ambil **Kristal Cahaya** di pulau itu, waspadai penjaga bayangan.
4. Hidupkan menara pulau tersebut (`E`, mengonsumsi 1 kristal) —
   menara menyala menjadi titik aman (checkpoint).
5. Ulangi untuk kelima pulau: Fajar, Karang, Kabut, Senja, Bintang.
6. Kembali ke Nenek Sari untuk menang.

## Kontrol

| Tombol | Aksi |
| --- | --- |
| `WASD` / panah | Bergerak / mengemudi perahu |
| `Shift` | Lari (stamina) |
| `E` | Bicara, hidupkan menara, pulih di tugu desa |
| `F` | Naik / turun perahu di dermaga ⚓ |
| Klik / `Spasi` | Ayunkan lentera melawan bayangan |
| `Tab` / `M` | Peta besar + rute |
| `H` | Bantuan |
| `P` / `Esc` | Jeda |
| `N` | Suara nyala / mati |
| `R` | Kembali ke titik aman / main lagi |

## Fitur

- Dunia terbuka 3600×2600 dengan 6 pulau bernama, landmark, dermaga,
  rumah, pohon, batu, bunga, dan NPC pemberi petunjuk.
- Dua moda perjalanan: jalan kaki di darat, perahu layar di laut —
  perahu hanya bisa mendarat di dermaga.
- Quest berantai dengan penanda tujuan, garis rute, panah arah tepi
  layar, jarak tujuan, dan minimap + peta besar.
- Musuh penjaga bayangan yang berpatroli dan mengejar, HP, stamina,
  buah lentera pemulih, tugu desa, checkpoint, skor, dan timer.
- Siklus siang–senja–malam, kunang-kunang, berkas cahaya menara
  berputar, partikel, dan suara WebAudio hasil generate.
- Layar judul, tutorial/bantuan, jeda, menang, dan kalah.

## Struktur entry

- `game/index.html` — seluruh game (statis, offline, tanpa build step).
- `main.ts` — menyalin `game/` + `screenshots/` ke `/output` dan menulis
  `dossier.json` dengan `buildDossier` dari `vendor/makefun-game.ts`.
- `serve.ts` — server lokal untuk bermain.
- `screenshots/` — 4 tangkapan layar asli dari game.
- `LICENSE` — lisensi MIT.

Uji dossier secara lokal:

```bash
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```
