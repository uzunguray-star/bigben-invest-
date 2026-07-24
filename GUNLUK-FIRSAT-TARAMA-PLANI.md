# Günlük Fırsat Tarama Planı — Araç, Ticari Araç ve Bisiklet İhaleleri (BK)

> Amaç: başkalarının gözden kaçırdığı lotları her gün sistematik olarak bulmak,
> hesaplayıcıyla maksimum teklifi belirlemek ve disiplinli teklif vermek.
> Bu belge 22 Temmuz 2026'da 14 paralel araştırma ajanıyla doğrulanan verilere dayanır.
> Uyarı: Bu bir ticaret işidir — kazanç garantisi yoktur; kurallar riski yönetmek içindir.

---

## 1. "Gözden kaçmış fırsat" nedir? (2+ sinyal = aday lot)

1. **Kötü ilan kalitesi:** bulanık/az fotoğraf, yanlış kategori, yazım hatalı başlık
   (örn. "Landrover", "Carera", "moutain bike") — aramada görünmez, az teklif alır.
2. **Kötü bitiş zamanı:** hafta içi sabah/gece biten açık artırmalar — az izleyici.
3. **Rezervsiz + düşük açılış:** "no reserve" ve £1'den başlayan lotlar.
4. **Yanlış platformda satış:** genel tasfiye müzayedesindeki tek araç/bisiklet
   (araç alıcıları orayı takip etmez).
5. **Ucuz çözümlü kusur:** "MOT yok", "anahtar yok", "akü bitik" — fiyatı çok,
   değeri az düşürür.
6. **Eksik bilgi:** model yılı/donanım yazılmamış; değer bilgili alıcıya gizli kalır.

## 2. Doğrulanmış kaynaklar ve tarama ritmi

| Kaynak | Ne satar | Günlük tarama URL'leri | Ritim / Not |
|---|---|---|---|
| **John Pye Vehicles** (johnpyevehicles.co.uk) | Araç, van, motosiklet, el konulmuş araçlar | `/Browse/C160534/Cars` · `/Browse/C5900643/Vans` · `/Browse/C5900647/Bikes` · `/SiteMap` (tüm kategoriler) | **Haftalık döngü: lotlar Pazartesi öğleden sonra yayınlanır, teklifler Çarşamba 10:00'dan itibaren biter** (3 dk anti-snipe). Görüş: Çrş 08:30–10:00, teslim: Per 16:00'a kadar. Teklif için kayıt + iade edilebilir depozito. Lot sayfasında konum, plaka, MOT tarihi, anahtar var/yok, önceki sahip sayısı görünür. |
| **John Pye genel/polis** (johnpyeauctions.co.uk) | Polis malı bisiklet, moped, elektronik | `/Listing/Browse` · `/Browse/C65281841/BIKES-AND-ACCESSORIES` | Sürekli dönen salon müzayedeleri (70+ salon). İndekste £6–£140 arası bisiklet lotları görüldü. Buyer's premium %25 + VAT. Acton salonu polis bisiklet/moped satışları yapar. |
| **Polis eBay mağazaları** | Bulunan/el konulan bisiklet ve eşyalar | `ebay.co.uk/str/sussexpoliceauctions` · `/str/leicesterpolicepropertydisposal` · `/str/leicesterpolicepocaproperty` · Thames Valley Police mağazası | Bumblebee kapandı; polis satışları artık eBay'de. Standart eBay komisyonsuz alıcı deneyimi. |
| **eBay BK "gözden kaçan ilan" taraması** | Her kategori | `ebay.co.uk/sch/i.html?_nkw=<arama>&LH_Auction=1&_sop=1&_ipg=240` (en yakın biten açık artırmalar) · No-Reserve Cars sayfası · yazım hatası aramaları | `_sop=1` = bitişe göre sırala; `LH_Auction=1` = sadece açık artırma. Yazım hatalı ilanlar için "Carera", "Specialised", "Landrover" gibi aramalar kaydedilir. Satılmış fiyat kıyası: "Sold items" filtresi. |
| **RAW2K** (raw2k.co.uk) | Hasarlı/kurtarılmış araçlar | `/vehicle-auctions` · `/all-cars` · `/vehicle-auctions/day/<gün>` | Günlük ve haftalık müzayedeler; ~260+ araç listede. Hasar kategorisi (Cat S/N) filtreleri var. Yeni başlayan için riskli — tamir bilgisi şart. |
| **Copart UK** (copart.co.uk) | Sigorta/hasar araçları | `/lotSearchResults` · `/auctionDashboard` | İzleme (watcher) hesabı ücretsiz; teklif için £100/yıl üyelik + kimlik. Bot koruması (Imperva) var — otomatik tarama zor, elle takip gerekebilir. |
| **Wilsons / BPI / i-bidder** | Devlet-tasfiye araçları, ticari van, ekipman | `wilsonsauctions.com/auctions/vehicle-auctions` · `/lots/car` · `bpiauctions.com/auctions/` · `i-bidder.com/en-gb/for-sale/automotive-and-vehicles` | Wilsons haftada 25+ araç müzayedesi (BK/İrlanda). i-bidder'da TLH gibi haciz/el koyma katalogları çıkar — "seized vehicle" katalogları en az izlenen köşedir. |
| **Salvage Market** (salvagemarket.co.uk) — *üyelik mevcut* | Hasarlı araç, motosiklet, ticari araç, **polis satışları (bisiklet dahil)** + geri kazanılmış parça eşleştirme | `/vehicle-list/motorcycles` · `/auction/items/?type=1&tab=4` (tüm satıcıların iki teker lotları) · yakın satıcıların alt siteleri: `<satıcı>.salvagemarket.co.uk/vehicle-list/?type=1` | e2e Total Loss Vehicle Management işletiyor (2009'dan beri, haftada 3.000+ araç). Çok satıcılı yapı: her tesis kendi alt alan adında satar (Reclamet, Brentwood, Traynors, DLH, MBS Salford, NE Motor Salvage...) — araçlar satıcı tesisinde, randevuyla görülebilir: **coğrafi olarak yakın satıcıları yer imine al**. **Anti-snipe: son 60 sn'deki her teklif +15 sn ekler** → son saniye taktiği çalışmaz; maks teklifini bitişten 2-3 dk önce ver, aşılırsa bırak. Trustpilot şikayetleri: hasar gizleyen satıcılar, düzenlenmiş fotoğraflar, beklenmedik depolama ücretleri → açıklamaya değil fotoğrafa/yerinde görüşe güven, teslimi geciktirme. |

*(BCA ve Manheim halka kapalı — yalnız motor trade. Bu plana dahil değiller.)*

## 3. Haftalık ritme oturtulmuş günlük rutin (30–45 dk)

| Gün | İş |
|---|---|
| **Pazartesi akşam** | John Pye'ın yeni haftalık araç lotları yayında → Cars/Vans/Bikes sayfalarını tara, aday listesi çıkar. |
| **Salı** | Adaylar için eBay "Sold items" fiyat kontrolü → hesaplayıcıya gir → her lot için maks teklif yaz. RAW2K + i-bidder yeni katalog taraması. |
| **Çarşamba sabah** | **John Pye teklif günü:** 10:00'dan itibaren bitişler; maks teklifini son dakikalarda ver, anti-snipe 3 dk uzatmayı hesaba kat. |
| **Her gün (10 dk)** | eBay "ending soonest" + polis mağazaları + yazım hatası aramaları. Kötü saatte biten (sabah 6–9, gece 23+) lotlara özellikle bak. |
| **Cuma** | Haftalık muhasebe: IslemTakip sayfasını güncelle, marj ve stok gün ortalaması, satılmayan stok için fiyat indirimi kararı. |

## 4. Karar kuralları (pazarlık edilemez)

- Maks teklif = `arac-ihale-alsat-hesaplayici.xlsx` → MaksTeklif sayfasının verdiği rakam. **İhale heyecanıyla üstüne çıkma.**
- Beklenen marj < %30 → alma.
- Tek lot, sermayenin %25'inden fazlasını bağlıyorsa → alma (ilk 3 ay).
- Görmediğin/çalıştığını duymadığın araca tam bütçe bağlama; John Pye'da Çarşamba sabah görüş saatini kullan.
- Bisiklette şasi numarası → BikeRegister kontrolü. Şüpheli geçmiş → alma.
- Hasarlı araç (Cat S/N) → tamir bilgin ve atölye erişimin yoksa alma.
- Her alım-satım aynı gün IslemTakip'e işlenir; işlenmemiş işlem "kâr" sayılmaz.

## 5. Otomasyon durumu ve gereksinimler

**Tespit:** Bu çalışma ortamının ağ politikası yalnız geliştirme altyapısına izin veriyor;
müzayede sitelerine giden tüm istekler proxy'de engellendi (CONNECT 403). Yani günlük
otomatik taramayı bu oturumdan kurabilmem için önce ağ izni gerekiyor.

**Seçenek A (önerilen):** Claude Code ortam ayarlarından (Claude Code on the web →
Environment → Network policy) şu alan adlarına izin verilirse, her gün otomatik çalışan
bir tarama rutini kurulabilir (lotları çekip kriterlere göre süzen ve kısa liste raporlayan):

```
johnpyevehicles.co.uk, www.johnpyeauctions.co.uk, www.johnpye.co.uk,
www.ebay.co.uk, www.raw2k.co.uk, www.copart.co.uk,
www.wilsonsauctions.com, www.bpiauctions.com, www.i-bidder.com,
www.salvagemarket.co.uk, www.salvagemarket.uk
```

**Seçenek B:** Ağ izni açılamıyorsa rutin elle yürütülür: yukarıdaki URL'ler tarayıcıda
yer imi klasörü yapılır, eBay'de kayıtlı aramalar + e-posta uyarıları kurulur (eBay bunu
kendi içinde ücretsiz yapar) ve günlük 30 dk ritim izlenir.

**Kullanıcıdan gerekenler:**
1. Kategori önceliği (bisiklet / moped-motosiklet / otomobil / van) ve lot başı bütçe tavanı.
2. Şehir/bölge — John Pye lotları fiziksel teslim ister; salon yakınlığı nakliye maliyetini belirler.
3. Hasarlı araç riski alınıp alınmayacağı (Cat S/N evet/hayır).
4. Hesaplar: John Pye kaydı (+iade edilebilir depozito), eBay hesabı; Copart kullanılacaksa £100/yıl üyelik.

## 6. Yasal not

Düzenli al-sat HMRC gözünde ticarettir: yıllık £1.000 üzeri ciroda Self Assessment kaydı
gerekir. Trader olarak satılan malda Consumer Rights Act sorumluluğu doğar. Araç al-satı
için motor trade sigortası ve DVLA bildirimleri gerekir. Kazanç garantisi yoktur; bu plan
riski yönetir, yok etmez.
