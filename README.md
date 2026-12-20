<div align="center">

<img src="header.svg" alt="Merhaba, ben Talha. Mobil ve web uygulamaları geliştiriyorum." width="100%"/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-talhamercan-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/talhamercan)
[![Huzur](https://img.shields.io/badge/Huzur-huzur.online-2E7D32)](https://huzur.online)
[![App Store](https://img.shields.io/badge/App_Store-Huzur-000000?logo=apple&logoColor=white)](https://apps.apple.com/app/id6760314977)

</div>

---

## 👋 Hakkımda

İstanbul'da yaşıyorum. Mobil uygulamaları fikirden mağazaya kadar uçtan uca geliştiriyorum: arayüz, arka uç, test, yayın ve hukuki uyum (KVKK, mağaza kuralları) dahil.

## 🧭 Neler yapıyorum

| Alan | Neler |
| --- | --- |
| 📱 **Mobil** | Flutter ve React Native (Expo) ile iOS ve Android uygulamaları, çoklu dil desteği (TR, EN, AR, ID), App Store yayın süreci |
| 🗄️ **Arka uç** | Supabase (PostgreSQL, satır bazlı güvenlik kuralları, Edge Functions), Firebase (Functions, Firestore), C# ile servisler |
| 🌐 **Web** | Hızlı statik siteler, SEO ve yapılandırılmış veri, Vercel ile yayın |
| ✅ **Kalite ve yayın** | Otomatik testler, GitHub Actions ile CI, sürüm ve build yönetimi |
| 🔐 **Gizlilik ve uyum** | KVKK aydınlatma ve açık rıza akışları, gizlilik politikası, mağaza gizlilik beyanları |

## 🌙 Öne çıkan: Huzur

<div align="center">
<a href="https://huzur.online"><img src="huzur-card.svg" alt="Huzur: namaz vakitleri, kıble pusulası, günlük ayet ve hadis, ibadet takibi" width="100%"/></a>
</div>

Türkiye'nin 81 ili için namaz vakitleri, kıble pusulası, günlük ayet ve hadis ile ibadet takibini bir araya getiren mobil uygulama.

📱 [App Store'dan indir](https://apps.apple.com/app/id6760314977) · 🌐 [huzur.online](https://huzur.online)

## 🎓 Devi

<div align="center">
<img src="devi-card.svg" alt="Devi: yapay zekâ destekli öğrenme uygulaması" width="100%"/>
</div>

Yapay zekâ destekli bir öğrenme uygulaması: React Native (Expo) ve Firebase ile geliştirdim. Türkçe arayüz, çekirdek akışlarda İngilizce çeviri; mobil uygulama, tanıtım sitesi ve yönetim paneli aynı kod tabanında.

## 🧪 Huzur'un mühendislik notları

Kod kapalı kaynak; burada yalnızca yaklaşımı özetliyorum.

<details>
<summary><b>Mimari ve kalite</b></summary>

- **Katmanlı, özellik bazlı yapı:** Her özellik kendi içinde veri, alan ve sunum katmanlarına ayrılır; durum yönetimi BLoC ile yapılır.
- **Önce yerel veri:** Namaz vakitleri ve ibadet kayıtları cihazda çalışır; internet yokken de kullanılabilir. Buluta eşitleme isteğe bağlıdır.
- **4 dil, sağdan sola yazım dahil:** Türkçe, İngilizce, Arapça ve Endonezce. Arayüz, RTL ve küçük ekranlarda otomatik testlerle denenir.
- **2.800'ün üzerinde otomatik test** ve her gönderimde çalışan CI.
- **Sürüm disiplini:** Her build numaralı, tekrarlanabilir bir betikle üretilir; yapılandırma kaynak koda gömülmez.

</details>

<details>
<summary><b>Gizlilik ve güvenlik yaklaşımı</b></summary>

- **Tasarımdan gizlilik:** Buluta eşitleme ve duyuru bildirimleri varsayılan olarak kapalıdır; kullanıcı ayrı ayrı açık rıza verir, istediği an geri çeker.
- **Rıza kaydı:** Hangi metnin hangi sürümüne ne zaman onay verildiği kayıt altındadır.
- **Yetki ayrımı:** Yönetim işlemleri sunucuda doğrulanır; istemciye güvenilmez.
- **Mağaza uyumu:** Hesap silme, satın almayı geri yükleme ve gizlilik beyanları baştan tasarlanır.

</details>

## 📂 Diğer çalışmalar

| Proje | Teknoloji | Açıklama |
| --- | --- | --- |
| [SigortaCRM](https://github.com/talhamercan/SigortaCRM) | JavaScript | Sigorta firmalarının kullandığı CRM sistemine örnek çalışma |
| [sql-query-advisor](https://github.com/talhamercan/sql-query-advisor) | C# | SQL sorguları için danışman aracı |
| [Subilet-Backend](https://github.com/talhamercan/Subilet-Backend) | C# | Bilet uygulaması arka ucu |
| [Not-Takip-app](https://github.com/talhamercan/Not-Takip-app) | C# | Not takip uygulaması |
| [Destek ve gizlilik sayfaları](https://github.com/talhamercan/uygulama-sayfalari) | HTML | Aboneliklerim, Fiş Kasam ve Alışkanlığım uygulamalarının gizlilik, koşullar ve destek sayfaları |
| [Gelir Gider: Aylık Bütçe](https://github.com/talhamercan/gelirgidertakip-destek) | HTML | Bütçe uygulamasının destek ve gizlilik sayfaları |

## 🛠️ Teknolojiler

<img src="tech-marquee.svg" alt="Flutter, Dart, C#, JavaScript, Python, Supabase, React Native, Firebase" width="100%"/>

---

<div align="center">

## 🇬🇧 English

</div>

Hi, I'm Talha, based in Istanbul. I build mobile apps end to end: UI, backend, testing, release and compliance (privacy law, store rules).

- **Mobile:** Flutter apps for iOS and Android, multilingual (TR, EN, AR, ID), App Store releases
- **Backend:** Supabase (PostgreSQL, row-level security, Edge Functions), C# services
- **Web:** fast static sites, SEO and structured data, Vercel
- **Quality and release:** automated tests, GitHub Actions CI, versioning
- **Privacy and compliance:** consent flows, privacy policies, store privacy disclosures

**Also: Devi**, an AI-assisted learning app built with React Native (Expo) and Firebase.

**Featured: Huzur**, a mobile app for prayer times across all 81 Turkish provinces, a qibla compass, a daily verse and hadith, and worship tracking. 📱 [App Store](https://apps.apple.com/app/id6760314977) · 🌐 [huzur.online](https://huzur.online)

<img src="footer.svg" alt="Uğradığın için teşekkürler · Thanks for stopping by" width="100%"/>
