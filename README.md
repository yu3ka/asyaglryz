# Cumalıkızık Konukevi

Bursa Cumalıkızık'ta, 700 yıllık Osmanlı köyünde restore edilmiş beş odalı butik konukevi için hazırlanmış ana sayfa tasarımı ve kodu.

Konukevinin sahipleri Fatma ve Osman Erdem'dir. Misafirlerin yarısından fazlası yabancı turist olduğu için tasarımda az yazı, çok görsel ve simge kullanıldı. Simgelerin yanında her zaman metin etiketi vardır ve sayfa Türkçe ile İngilizce okunabilir.

## Tasarım (Figma)

**[Cumalıkızık Konukevi · Figma tasarımı](https://www.figma.com/design/NlyEkGZM5OPY7JqUb54cK5/Cumal%C4%B1k%C4%B1z%C4%B1k-Konukevi?node-id=0-1&t=LIss8VTgoUDXp9CH-1)**

### Stil rehberi

| Renk | Kod | Kullanım |
| --- | --- | --- |
| Koyu yeşil | `#173C32` | Ana renk, koyu bölümler |
| Arka plan yeşili | `#102D26` | Hero ve yorumlar arka planı |
| Altın / Bronz | `#B58B55` | Vurgu, butonlar, simgeler |
| Açık krem | `#F7F5EF` | Sayfa zemini |
| Beyaz | `#FFFFFF` | Kartlar |
| Ana metin | `#30362F` | Gövde metni |
| İkincil metin | `#777B73` | Açıklamalar |

| Yazı tipi | Kullanım |
| --- | --- |
| Playfair Display | Ana başlıklar ve bölüm başlıkları |
| DM Sans | Normal metin, menü ve butonlar |

### Zorluk: kimler zorlanabilir, tasarım ne yapıyor?

| Kullanıcı | Olası zorluk | Tasarımdaki çözüm |
| --- | --- | --- |
| Renk körlüğü olan kullanıcı | Renkle verilen bilgiyi ayırt edememe | Hiçbir bilgi yalnızca renkle verilmez. Her simgenin yanında metin vardır (örneğin "2 kişi", "Kahvaltı dahil"). Metin ve zemin arasında yüksek kontrast kullanılır. |
| Büyük yazı isteyen kullanıcı | Küçük yazıyı okuyamama | Yazı boyutları `rem` ve `clamp()` ile tanımlıdır, tarayıcıda yazı büyütüldüğünde düzen bozulmaz. Gövde metni 16 px ve üzeridir. |
| Yaşlı kullanıcı | Karmaşık menü, küçük butonlar, hızlı hareket | Menü beş net öğeden oluşur. Butonlar ve form alanları geniş dokunma alanına sahiptir. Sistem "hareketi azalt" ayarındaki kullanıcılar için animasyonlar kapatılır. Klavye ile gezinirken odak çerçevesi görünür. |
| Yabancı turist | Türkçe bilmeme | Sayfa Türkçe ve İngilizce okunabilir. Anlatım simgeler ve görsellerle desteklenir. |

## Erişilebilirlik raporu

Müşteri sitesi Chrome Lighthouse (F12 → Lighthouse → Accessibility) ile tarandı.

| | Puan |
| --- | --- |
| Düzeltmeden önce | **73 / 100** |
| Düzelttikten sonra | **90 / 100** |

### Düzeltilen 3 sorun

1. **Açık zeminde bronz renkli yazıların kontrastı düşüktü.** Bölüm üst başlıkları ve makale etiketleri `#B58B55` renginde, `#F7F5EF` zeminde yaklaşık 2,8:1 kontrasta sahipti (en az 4,5:1 gerekir). Bu yazılarda paletten türetilen `--vurgu-koyu` kullanıldı, kontrast yaklaşık 6:1'e çıktı.
2. **İkincil açıklama metninin gri tonu yeterince koyu değildi.** `#777B73` rengi açık zeminde yaklaşık 4:1 kontrastla sınırın altında kalıyordu. Bu renk yerine `--metin` ve `--acik` karışımı olan `--metin-soluk` kullanıldı, kontrast yaklaşık 6:1 oldu.
3. **Koyu yeşil zeminde küçük bronz yazılar ve soluk ipucu metni zor okunuyordu.** Hero ve koyu bölümlerdeki üst başlıklar açık bronz tona (`--vurgu-acik`) taşındı, "Kaydır" ipucunun opaklığı artırıldı.

## Sayfa bölümleri

1. Üst bant: logo, menü, TR/EN geçişi, rezervasyon butonu
2. Hero: köy silüeti, başlık, butonlar, kısa bilgi etiketleri
3. Rezervasyon çubuğu: giriş, çıkış, kişi sayısı
4. Olanaklar: kahvaltı, Wi-Fi, otopark, köy gezisi, fotoğraf köşeleri
5. Odalar: Ihlamur Odası, Ceviz Odası, Kızık Süiti (Flexbox ile sarmalanan kartlar)
6. Köy kahvaltısı
7. Köy gezisi
8. İçerik + yan sütun: köy rehberi makaleleri, hızlı bilgi ve konum
9. Misafir yorumları
10. İletişim ve alt bilgi

## Tasarım ve sayfa karşılaştırması

Figma tasarımı ile kodlanan sayfa bölüm bölüm yan yana verilmiştir.

![Deneme 1](görsel_2026-12-13_170911955.png)
![Deneme 2](görsel.png)
![Deneme 3](figma.png)
