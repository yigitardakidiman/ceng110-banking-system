# Basit Bankacılık Sistemi

[English](README.md) · **Türkçe**

Python ile Nesne Yönelimli Programlama (OOP) ilkeleri ve temel veri yapıları kullanılarak geliştirilmiş, konsol tabanlı bir bankacılık uygulaması.

## Özellikler

* **Hesap Yönetimi:** Yeni hesap açma ve hesap numarasıyla güvenli giriş.
* **Finansal İşlemler:** O(1) zaman karmaşıklığıyla para yatırma, çekme ve hesaplar arası transfer.
* **İşlem Takibi:** **Stack (LIFO)** veri yapısıyla anlık işlem geçmişi takibi.
* **Sıralama Algoritmaları:** Tüm hesapları **Bubble Sort** O(N²) ile bakiyeye göre azalan sırada listeleme.
* **Yönetici Görünümü:** Bankanın toplam varlıkları, toplam hesap sayısı ve tüm kullanıcıların son işlemlerini gösteren kapsamlı bir özet.
* **Tekrar Kaydı Önleme:** Aynı hesap sahibi adıyla birden fazla hesap açılmasını engelleyen, büyük/küçük harf duyarsız kontrol.

## Proje Yapısı

```
OTU-CENG-Simple-Banking-System/
│
├── src/                                          # Kaynak kod dizini
│   ├── account.py                                # Account ADT - Tekil hesap yönetimi
│   ├── bank.py                                   # Bank ADT - Sistem düzeyindeki işlemler
│   ├── main.py                                   # Giriş noktası - Konsol arayüzü
│   ├── test_banking.py                           # Otomatik test paketi
│   └── transaction.py                            # Transaction ve TransactionStack ADT'leri
│
├── CENG110 - Simle Banking System Report.pdf     # Proje raporu
└── README.md                                     # Bu dosya - Proje dokümantasyonu
```

### Dosya Açıklamaları

* **main.py** - Bankacılık sisteminin konsol arayüzü
  - Menü sistemine sahip BankingUI sınıfı
  - Hesap açma, giriş, para yatırma, çekme ve transfer metotları
  - Yönetici görünümü ve sıralı listeleme fonksiyonları
  
* **bank.py** - Bank soyut veri tipi (ADT)
  - Tüm hesapları bir dictionary içinde yöneten Bank sınıfı
  - CRUD ve sıralama için O(1) ile O(N²) arası karmaşıklıkta işlemler
  - Para yatırma, çekme, transfer ve raporlama fonksiyonları
  
* **account.py** - Account soyut veri tipi (ADT)
  - Tekil banka hesapları için Account sınıfı
  - Kapsülleme için private nitelikler
  - Bakiye yönetimi ve işlem geçmişi takibi
  
* **transaction.py** - İşlem yönetim sistemi
  - Finansal işlemleri kaydeden Transaction sınıfı
  - Python list ile LIFO stack gerçekleyen TransactionStack sınıfı
  - 8 stack işlemi (push, pop, peek, isEmpty, size vb.)
  
* **test_banking.py** - Otomatik test paketi
  - Gerekli tüm senaryoları kapsayan 8 test durumu
  - Özel assert_true() ve assert_equal() metotları
  - Normal durumlar, uç durumlar, geçersiz girdiler ve tekrar eden kayıtlar için testler

## Gereksinimler

* Sisteminizde **Python 3.x** kurulu olmalı.
* Harici bir kütüphane gerekmez (proje `datetime` ve `os` gibi yerleşik modülleri kullanır).

## Derleme ve Çalıştırma Adımları

### 1. Bankacılık Uygulamasını Çalıştırma

Bankacılık sistemini başlatmak için `main.py` dosyasını çalıştırmanız gerekiyor. Terminali ya da komut istemini açıp şu komutları çalıştırın:

```bash
cd OTU-CENG-Simple-Banking-System/src
python main.py
```

Uygulama açıldıktan sonra ilgili numaraları yazarak menüler arasında gezinebilirsiniz.

### 2. Birim Testlerini Çalıştırma

Proje, özel test doğrulamalarıyla yazılmış kapsamlı bir test paketi içeriyor. Tüm bileşenlerin doğru çalıştığını kontrol etmek için şunu çalıştırın:

```bash
cd OTU-CENG-Simple-Banking-System/src
python test_banking.py
```

Sistem doğru çalışıyorsa 8 testin hepsinin %100 başarıyla geçtiğini görmelisiniz (8/8 test geçti).
