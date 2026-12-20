# Aşağıdaki metni olduğu gibi kopyalayıp GitHub depondaki README.md dosyasının içine yapıştırabilirsin (köşeli parantez içindeki kullanıcı adını kendi GitHub kullanıcı adınla değiştirmen yeterli).
# 🌱 AgroHelper

**Ziraat mühendisleri, tarım danışmanları ve üreticiler için açık kaynaklı, yapay zeka destekli tarımsal karar destek ve saha raporlama uygulaması.**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Status: Geliştirme Aşamasında](https://img.shields.io/badge/Durum-Aktif%20Geliştirme%20(MVP)-brightgreen.svg)]()
[![Open Source](https://img.shields.io/badge/Açık%20Kaynak-Katkıya%20Açık-blue.svg)]()

---

## 🎯 Amacımız Ne?

Sahada bilimsel ve uygulanabilir bir yetiştiricilik planı hazırlamak; iklim verileri, akademik kaynaklar, toprak-su laboratuvar analizleri, bitki koruma ruhsatları ve maliyet tabloları arasında saatler süren çapraz kontroller gerektirir.

**AgroHelper**, bu mühendislik iş yükünü şeffaf, denetlenebilir ve herkesin ücretsiz erişebileceği açık kaynaklı bir platformda birleştirir. Temel felsefemiz **ölçeklenebilir sadeliktir**:

- **Yalnızca 2 zorunlu bilgiyle** (**Ekilecek Ürün** + **Arazi Konumu**) hızlı ve tutarlı bir teknik rapor oluşturabilirsiniz.
- Dilerseniz **toprak ve sulama suyu analizini, sulama altyapısını, hedef hasat tarihini, münavebe geçmişini, kira/fırsat maliyetini ve kendi akademik PDF kaynaklarınızı** ekleyerek raporu doğrudan parsel bazlı kapsamlı bir **Saha Yetiştiricilik Master Planı**na dönüştürebilirsiniz.

---

## ⚙️ Nasıl Çalışır? (3 Katmanlı Hibrit Mimari)

Tarımda tek bir hatalı gübre karışımı, yanlış doz veya eksik hasat bekleme süresi (PHI) tüm sezonun emeğini riske atar. Bu nedenle AgroHelper her şeyi yapay zekaya tahmin ettiren sıradan bir sohbet aracı değil, üç katmanlı bir mühendislik sistemidir:

1. **Deterministik Agronomi ve Matematik Motoru (Python):** FAO-56 Penman-Monteith yöntemiyle günlük, aylık ve yıllık bitki su ihtiyacı ($ET_c$), Gelişme Derece Günleri (GDD) tabanlı teorik Yaprak Alanı İndeksi (LAI), fide/viyol/boru metrajı, toprak-su kalibrasyon eşikleri, gübre karışabilirlik yasakları ve birim maliyet stres testi kesin kodlarla hesaplanır.
2. **Canlı İklim Verisi ve Doğrulanmış Ürün Bilgi Kartları:** Seçilen konumun geçmiş iklim verileri ücretsiz **Open-Meteo** servisinden otomatik çekilir. Bitkiye özgü sıcaklık eşikleri, bölgesel çeşit profilleri, besin bütçeleri ve hastalık-zararlı bilgileri ziraat mühendislerinin doğruladığı yapısal JSON dosyalarından (`data/crops/`) okunur.
3. **Yapay Zeka Sentezi ve Kaynak Analizi:** Serbest metinle girilen ürünleri analiz eder; kullanıcı kendi akademik makalesini veya saha kılavuzunu PDF olarak yüklerse raporu önce bu kaynağa göre sentezler.

---

## 📄 3 Esnek Çıktı Modu

AgroHelper, kullanıcıları abonelik veya API maliyetine zorlamadan herkese açık çalışır:

| Çıktı Modu | API Anahtarı Gerekir mi? | Ne Sunar? |
| :--- | :---: | :--- |
| **1. Basit / Standart PDF** | ❌ Hayır (Ücretsiz) | İklim özeti, günlük/aylık/yıllık bitki su ihtiyacı, LAI grafiği, temel takvim, bölgesel 5 çeşit tablosu, standart gübre-ilaç listesi ve ham maliyet hesabı. |
| **2. Hazır Yapay Zeka Promptu** | ❌ Hayır (Ücretsiz) | Tüm kullanıcı girdilerini ve arka planda hesaplanan kesin mühendislik rakamlarını tek tıkla kopyalanabilir bir Master Prompt'a paketler. İstediğiniz yapay zekaya yapıştırarak tam kapsamlı raporu ücretsiz alabilirsiniz. |
| **3. Kapsamlı Master PDF** | ✅ Evet *(Kendi API Anahtarınız)* | Yapay zekaya ve varsa yüklenen harici PDF kaynaklarına doğrudan bağlanarak tüm tabloları, ağırlıklı risk analizini, hasat senaryolarını ve saha kurallarını tek tıkla tam kapsamlı PDF olarak indirir. *(API anahtarları sunucuda saklanmaz.)* |

---

## 📋 Kapsamlı Rapor İçeriği

- **Bölgesel 5 Çeşit Kıyaslaması:** Islahçı, olgunlaşma süresi, verim/form özellikleri, genetik dayanımlar ve pazar/depo uyumu.
- **İklim Uygunluğu, Bitki Su İhtiyacı ($ET_c$), LAI ve Risk Analizi:** Günlük/aylık/yıllık su tüketimi, gelişim evrelerine göre LAI grafiği ve 6 faktörlü ağırlıklı iklim-saha risk puanlaması.
- **Toprak ve Sulama Suyu Kalibrasyonu:** 0–30 cm toprak analizi ve sulama suyu parametrelerine göre otomatik gübre ve sistem yıkama revizyon kuralları.
- **Üretim Takvimi ve Hasat Senaryoları:** Tohum ekiminden hasada kadar biyolojik gerekçeli saha takvimi, tek seferde dikim ve kademeli parsel alternatifleri.
- **Haftalık Gübreleme Programı ve İdeal Besin Bütçesi:** Saf madde ($N\text{-}P_2O_5\text{-}K_2O$) dengesi ve zorunlu tank karışabilirlik kuralları.
- **Hastalık ve Zararlı Yönetimi:** Sahada teşhis belirtileri, kritik dönemler, etken madde rotasyonu ve örnek ürünler.
- **Maliyet Stres Testi ve Malzeme Listesi:** Kira/fırsat maliyeti, işçilik senaryoları, başa baş birim maliyet ve sezonluk toplam malzeme listesi.

---

## 🗂️ Proje Klasör Yapısı

Kod katmanı ile tarımsal bilgi tabanı birbirinden ayrı tutulur; böylece **yazılım bilmeyen ziraat mühendisleri** de projeye kolayca veri ekleyebilir:

```text
agrohelper/
├── app.py                     # Aşamalı (çok sayfalı) Streamlit kullanıcı arayüzü
├── engine/
│   ├── climate_water.py       # Open-Meteo iklim verisi, FAO-56 su ihtiyacı ve LAI
│   ├── agronomy_math.py       # Fide, hidrolik, toprak/su kalibrasyonu ve maliyet motoru
│   ├── prompt_builder.py      # API'siz kopyalanabilir Master Prompt üreticisi
│   └── pdf_generator.py       # Basit PDF ve Kapsamlı Master PDF oluşturucu
├── data/
│   └── crops/                 # Mühendislerin yeni ürün/çeşit ekleyeceği bilgi kartları
│       └── beyaz_lahana.json  # İlk pilot ürün bilgi kartı
└── README.md

🗺️ Yol Haritası
 * [x] Mimari tasarım, 6 katmanlı veri giriş modeli ve hedef Master Plan standardının belirlenmesi
 * [x] İlk pilot ürün bilgi kartı şemasının hazırlanması (beyaz_lahana.json)
 * [ ] Aşamalı arayüzün (Streamlit) ve Open-Meteo / FAO-56 su-LAI hesaplama motorunun yayına alınması
 * [ ] API'siz Basit PDF ve Hazır Prompt çıktılarının tamamlanması
 * [ ] API destekli Kapsamlı Master PDF ve harici PDF kaynak (RAG) okuma modülü
 * [ ] Topluluk katkılarıyla yeni ürün kartları (domates, buğday, mısır, ayçiçeği vb.) ve bölgesel çeşit kütüphanesi
 * [ ] İleri faz: Uydu görüntüsü (Sentinel-2) tabanlı parsel bazlı gerçek NDVI / LAI takibi
🤝 Nasıl Katkı Sağlayabilirsiniz?
AgroHelper hem ziraat mühendislerinin hem de yazılımcıların ortak emeğiyle büyüyecek şekilde tasarlanmıştır.
🌾 Ziraat Mühendisleri ve Akademisyenler İçin (Kod Bilgisi Gerekmez)
 * data/crops/ klasöründeki örnek bir ürün dosyasını kopyalayarak uzman olduğunuz bir bitkinin iklim eşiklerini, bölgesel 5 çeşidini, gübre bütçesini veya hastalık-zararlı listesini ekleyebilirsiniz.
 * Mevcut hesaplama formüllerinde veya tarımsal kurallarda gördüğünüz eksikleri Issues sekmesinden bildirebilirsiniz.
💻 Yazılımcılar ve Tasarımcılar İçin
 * Arayüz iyileştirmeleri, PDF şablon tasarımı, laboratuvar PDF'lerinden otomatik veri okuma (OCR), yeni API/yerel model (Ollama vb.) entegrasyonları ve test süreçleri için Pull Request gönderebilirsiniz.
Katkı süreci:
 * Repoyu Fork edin.
 * Yeni bir dal açın (git checkout -b feat/yeni-ozellik veya data/yeni-urun).
 * Değişikliklerinizi kaydedip (Commit) Pull Request açın.
⚠️ Yasal ve Teknik Sorumluluk Reddi
AgroHelper bir karar destek ve mühendislik hesaplama aracıdır. Raporda yer alan bitki koruma etken maddeleri, örnek ticari ürünler ve gübreleme önerileri teknik referans amaçlıdır. Herhangi bir tarımsal uygulama öncesinde ilgili ürünün güncel ruhsat durumu, dekara dozu ve Hasat Bekleme Süresi (PHI) mutlaka T.C. Tarım ve Orman Bakanlığı BKÜ veritabanından, ürün etiketinden ve yetkili bir ziraat mühendisinin saha gözleminden teyit edilmelidir.
📜 Lisans
Bu proje MIT Lisansı ile lisanslanmıştır. Özgürce kullanabilir, geliştirebilir ve paylaşabilirsiniz. Detaylar için LICENSE dosyasına bakınız.
> 💡 Proje Kurucusu: @tunahancavvus — Sorularınız, yeni ürün önerileriniz veya iş birlikleri için GitHub Issues sekmesini kullanabilirsiniz.
> 

**GitHub'a eklemek için:** `agrohelper` deponun ana sayfasında `README.md` dosyasına tıkla → sağ üstteki **kalem (Edit)** simgesine bas → içindeki eski yazıyı silip bunu yapıştır → sağ üstten yeşil **Commit changes** butonuna tıkla.

