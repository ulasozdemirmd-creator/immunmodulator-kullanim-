# İmmünsüpresyon Öncesi Tarama Planlayıcı – yüklenebilir uygulama (PWA)

Çocukta immünsüpresif, biyolojik ve JAK inhibitörü tedavileri öncesinde ilaca özgü enfeksiyon taraması, sonuç yorumu, profilaksi (ağırlığa göre doz) ve **tarihli uygulama planı** (tetkik, profilaksi, aşı, son tarihler, izlem) üretir. Aşı Yakalama Planlayıcı ile aynı mantıkta çalışır: telefona ve bilgisayara **uygulama olarak yüklenir**, kendi simgesiyle açılır, **internet olmadan çalışır** ve girilen hasta verisi cihazdan çıkmaz.

## Klasör içeriği

| Dosya | Görevi |
|---|---|
| `index.html` | Uygulamanın tamamı (arayüz + karar motoru + planlayıcı) |
| `manifest.webmanifest` | Ad, simge, renk; "yüklenebilir uygulama" tanımı |
| `sw.js` | Çevrimdışı çalışma ve sürüm güncelleme |
| `icons/` | Uygulama simgeleri |
| `CHANGELOG.md` | Sürüm ve kural değişiklik kaydı |
| `KANIT-NOTLARI.md` | Her kuralın dayandığı kaynak ve sayfa |
| `.nojekyll` | GitHub Pages'in dosyaları olduğu gibi yayınlaması için |

## 1. Yayınlama (GitHub Pages, ücretsiz)

1. github.com → **+ → New repository**. Ad örneği: `is-tarama` (diğer uygulamalardan ayrı, yeni depo). **Public** → **Create repository**.
2. **uploading an existing file** bağlantısı → bu klasörün **içindeki** dosya ve klasörleri (`index.html`, `sw.js`, `manifest.webmanifest`, `icons` klasörü…) sürükleyip bırakın → **Commit changes**. Zip dosyasının kendisini yüklemeyin.
   - Telefondan yüklerken klasör seçilemez: önce **Add file → Create new file** ile `icons/not.txt` oluşturun, sonra `icons` klasörüne girip resimleri **Upload files** ile yükleyin.
3. **Settings → Pages** → *Deploy from a branch* → **main** / **(root)** → **Save**.
4. 1–2 dakika sonra adres: `https://KULLANICIADI.github.io/is-tarama/`

## 2. Cihaza yükleme

- **Android (Chrome):** adresi açın → **Bu cihaza yükle** düğmesi veya menü ⋮ → **Uygulamayı yükle / Ana ekrana ekle**.
- **iPhone / iPad (Safari):** **Paylaş** → **Ana Ekrana Ekle** (iOS'ta yalnız Safari ile).
- **Windows / macOS (Chrome, Edge):** adres çubuğundaki yükle simgesi veya **Bu cihaza yükle**.

İlk açılıştan sonra internetsiz çalışır; başlıkta "Çevrimdışı" etiketi görünür.

## 3. Kullanım

1. **Çocuk:** doğum tarihi, ağırlık (dozlar için), boy (vücut yüzeyi için).
2. **Planlanan tedavi:** hastalık, başlangıç tarihi; ilaca dokunun → 1. kez *planlanan*, 2. kez *halen*, 3. kez kaldır. Glukokortikoidde doz ve süre.
3. **Özel durum katmanları:** TB teması, Strongyloides, PJP risk faktörleri, HCV riski, aspleni, IVIG/VZIG, önceki rituksimab, anne gebelikte anti-TNF.
4. **Aşı öyküsü** ve **tetkik sonuçları** (girildikçe plan güncellenir; TDT eşiği BCG ve immünsüpresyon durumuna göre otomatik seçilir).
5. Çıktı: **Uygulama planı** (tarihli: bugün istenecek tetkikler, LTBE/Strongyloides/HBV tedavisi, aşı dozları ve aralıkları, canlı/inaktif aşı son günleri, C5 için meningokok son günü, tedavi başlangıcı + PJP profilaksisi, TB/HBV izlemi, rapeller), **Tarama ve bağışıklık durumu**, **Ayrıntılı öneriler ve kaynaklar**.
6. **Yazdır / PDF**, **Planı CSV indir**, **Hasta dosyasını kaydet (.json)** / **Hasta dosyası aç**.

## 4. Güncelleme yayınlama

1. `index.html` içinde `APP_VERSION` (ve kural değiştiyse `RULES_DATE`) güncellenir.
2. `sw.js` içindeki `const VERSION` **aynı numara** yapılır.
3. `CHANGELOG.md`'ye değişiklik, kaynağı ve kontrol eden hekim yazılır; değişen dosyalar aynı adla yüklenir.

Kullanıcı uygulamayı açtığında altta **"Yeni sürüm hazır"** çubuğu çıkar; "Şimdi yenile"ye basmadan sayfa yenilenmez. Açık kalan uygulama saatte bir güncelleme kontrolü yapar.

## 5. Veri ve gizlilik

- Hasta bilgisi yalnız o anki ekranda tutulur; tarayıcı belleğine yazılmaz, sunucuya gönderilmez.
- Kalıcı kayıt yalnız indirilen `.json` hasta dosyasıyla olur; bu dosya kişisel sağlık verisidir (KVKK). Mümkünse ad yerine protokol numarası kullanın.

## 6. Kanıt tabanı ve sınırlar

T.C. SB Tüberküloz Tanı ve Tedavi Rehberi 2026 (3. baskı, Nisan 2026); EULAR 2022; İspanya Pediatrik Romatoloji Derneği pozisyon bildirgeleri (Eur J Pediatr 2022–2023); EULAR/PReS 2021; CDC/ACIP (immünsüpresyonda aşı, antikor ürünü aralıkları, çocuk aşı takvimi notları, risk grubu pnömokok, meningokok, Strongyloides); EASL 2017; ECCO 2021; FDA etiketleri (tofasitinib, barisitinib, ekulizumab, sekukinumab, mepolizumab). Ayrıntı `KANIT-NOTLARI.md` dosyasında.

Doğrulanamadığı için doz verilmeyenler: C5 inhibitöründe penisilin profilaksisi, entekavir/tenofovir pediatrik dozları, ruksolitinib/upadasitinib başlangıç eşikleri. Klinik karar destek aracıdır; nihai karar hastayı izleyen hekime aittir.

## 7. Düzenleyici not

Bireysel hasta için öneri üreten yazılım, **dağıtıldığında** Tıbbi Cihaz Yönetmeliği kapsamında tıbbi cihaz yazılımı sayılabilir. Kapalı kullanıcı grubunda eğitim ve karar desteği amaçlı kullanım ile herkese açık dağıtım arasında fark vardır; geniş dağıtım öncesinde TİTCK görüşü önerilir. GitHub Pages adresi bağlantıyı bilen herkese açıktır.
