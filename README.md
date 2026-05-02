<div align="center">
  <h1>🇹🇷 Zemberek Web NLP Platformu</h1>
  <p><b>Gelişmiş Türkçe Doğal Dil İşleme ve Sözdizimsel Çözümleme (Cümlenin Ögeleri) Web Uygulaması</b></p>
  <img src="https://img.shields.io/badge/Python-3.8+-blue.svg" alt="Python">
  <img src="https://img.shields.io/badge/Flask-Web_Framework-black.svg" alt="Flask">
  <img src="https://img.shields.io/badge/Zemberek-NLP-red.svg" alt="Zemberek">
</div>

---

## 📖 Proje Hakkında

**Zemberek Web NLP**, Türkçe doğal dil işleme kütüphanesi olan [Zemberek-Python](https://github.com/obulat/zemberek-python) altyapısını kullanarak geliştirilmiş, modern ve kullanıcı dostu bir arayüze sahip kapsamlı bir NLP platformudur. 

Bu projenin en çok öne çıkan özelliği, Zemberek'in sunduğu morfolojik analiz verilerini işleyerek **Türkçe Cümlenin Ögelerini (Özne, Yüklem, Nesne, Tümleç vb.)** yüksek doğrulukla ve kelime gruplarını (tamlamalar, sıfat-fiil öbekleri vb.) bölmeden tespit eden özel algoritmasıdır.

## ✨ Temel Özellikler

- 🔍 **Cümlenin Ögeleri Analizi (Syntactic Parsing):** 
  - Gelişmiş "Geriye Yayılma (Backward Propagation)" algoritması.
  - İsim tamlamaları, sıfat tamlamaları ve birleşik kelimeleri akıllıca gruplama.
  - Sıfat-fiil öbeklerinin (-an, -en, -dık, -acak) iç yapısındaki kelimeleri ana ismin ögesine bağlama.
  - İsim/Sıfat yüklemlerini (sıfır-kopula) başarılı şekilde tanıma.
- ✨ **Metin Normalizasyonu:** Bozuk Türkçe metinleri düzeltme (örn. "Yrn grşrz" -> "Yarın görüşürüz").
- 📝 **Yazım Kontrolü:** Hatalı yazılmış kelimeleri tespit etme ve en uygun önerileri sunma.
- ✂️ **Cümle Sınırı Tespiti:** Paragrafları doğru bir şekilde cümlelerine ayırma.
- 🔬 **Morfolojik Analiz:** Kelimelerin kök, gövde, ek ve tür (POS) bilgilerini Türkçe olarak listeleme.
- 🎯 **Anlam Ayrıştırma (Disambiguation):** Bir kelimenin cümle içindeki bağlamına göre en doğru morfolojik çözümlemesini bulma.
- 🧩 **Gövde Bazlı Tokenizasyon:** Kelimeleri noktalama işaretlerinden ayırıp sözlükteki yalın gövdelerini (lemma) çıkarma.

## 🚀 Kurulum ve Çalıştırma

Projeyi yerel makinenizde çalıştırmak için aşağıdaki adımları izleyebilirsiniz.

### 1. Gereksinimler
- Python 3.8 veya üzeri
- Java 8+ (Zemberek JVM üzerinde çalıştığı için sisteminizde Java kurulu olmalıdır)

### 2. Projeyi Klonlayın
```bash
git clone https://github.com/kerimgedik07/zemberek-web.git
cd zemberek-web
```

### 3. Gerekli Kütüphaneleri Yükleyin
```bash
pip install -r requirements.txt
```
*(Eğer `requirements.txt` yoksa şu paketleri kurun: `pip install flask zemberek-python`)*

### 4. Uygulamayı Başlatın
```bash
python app.py
```
Uygulama başarıyla başlatıldıktan sonra tarayıcınızdan http://localhost:8080 adresine giderek arayüze erişebilirsiniz.

## 🧠 Algoritma Detayları: Cümlenin Ögeleri

Projedeki öge bulma mantığı 4 aşamalı (pass) bir algoritmadan oluşur:
1. **Pass 1 (Temel Atama):** Kelimelerin morfolojik etiketleri (Nominative, Accusative vb.) üzerinden temel roller (Özne, Belirtili Nesne vb.) atanır. Niteleyici kelimelere geçici `?` işareti konur.
2. **Pass 2 (Geriye Yayılma):** Cümlenin sonundan başına doğru ilerleyerek tamlamalar ve niteleyiciler birleştirilir. Sıfat-fiillerin öncesindeki argümanlar ana ismin rolünü miras alır.
3. **Pass 3 (Belirtisiz Nesne Tespiti):** Yalın haldeki isimlerin yükleme olan yakınlıklarına ve fiilin kişi ekine göre Belirtisiz Nesne olup olmadıkları saptanır.
4. **Pass 4 (Gizli/Kopula Yüklem):** Cümle sonunda düşmüş olan (sıfır-kopula) "dır/dir" ekleri tespit edilerek ismin/sıfatın yüklem olduğu durumlar çözümlenir.

## 💻 Kullanılan Teknolojiler

- **Backend:** Python, Flask
- **NLP Motoru:** Zemberek-Python, JPype
- **Frontend:** HTML5, Vanilla CSS, JavaScript (Fetch API)
- **Arayüz Tasarımı:** Glassmorphism, Dark Mode, Modern CSS animasyonları

## 🤝 Katkıda Bulunma

Geliştirmelere açığız! Katkıda bulunmak isterseniz lütfen bir "Pull Request" oluşturun veya tespit ettiğiniz hataları "Issues" sekmesinden bildirin.

## 📄 Lisans

Bu proje açık kaynaklıdır ve MIT Lisansı ile lisanslanmıştır. Zemberek altyapısının kendi lisans koşullarını ayrıca inceleyebilirsiniz.
