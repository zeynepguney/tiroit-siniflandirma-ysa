# Tiroit Fonksiyon Durumunun Dört Sınıflı Sınıflandırılması

Yapay Sinir Ağları (F26) dönem ödevi. UCI Thyroid Disease (thyroid0387) verisi üzerinde
dört sınıf ayırt edilmektedir: **normal, kompanse hipotiroidi, primer hipotiroidi, hipertiroidi**.

Altı farklı algoritma ailesi karşılaştırılmıştır: Lojistik Regresyon, KNN, SVM (RBF),
Random Forest, XGBoost ve Yapay Sinir Ağı (MLP). Tüm modeller aynı train/validation/test
bölmesini (%70/%15/%15, tabakalı, `random_state=42`) ve aynı ön işleme hattını kullanır.

## İçerik

| Dosya / klasör | Açıklama |
|---|---|
| `tiroit_siniflandirma_v2.ipynb` | Ana çalışma: veri hazırlama, EDA, ön işleme (Pipeline), altı model, ANN mimari/hiperparametre denemeleri, validation ile model seçimi, test değerlendirmesi, permütasyon önemi |
| `tiroit_tekrarli_bolme.ipynb` | Sağlamlık analizi: 10 farklı tohum × 3 bölme oranı (%70/15/15, %80/10/10, %60/20/20); her tekrarda ayarlar yeniden seçilir |
| `data/` | UCI veri dosyası (`thyroid0387.data`) ve açıklaması (`thyroid0387.names`) |
| `outputs_v2/` | Ana notebook'un tabloları (CSV) ve 600 dpi şekilleri |
| `outputs_tekrar/` | Sağlamlık analizinin tabloları ve şekilleri; `tekrar_sonuclari.csv` 30 tekrarın ham sonuçlarıdır |
| `requirements.txt` | Sonuçların üretildiği paket sürümleri |

## Çalıştırma

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/jupyter notebook
```

Önce `tiroit_siniflandirma_v2.ipynb`, sonra `tiroit_tekrarli_bolme.ipynb` çalıştırılır.

- Sonuçlar **Python 3.13, scikit-learn 1.10.0, XGBoost 3.4.1** ile üretilmiştir. Notebook'ların ilk hücresi kurulu sürümleri yazdırır.
- scikit-learn 1.10'da Lojistik Regresyon'un düzenlileştirme parametresi `alpha` (= 1/C) olarak verilir; daha eski sürümlerde kod otomatik olarak eşdeğer `C` değerlerini kullanır. Bu durumda Lojistik Regresyon sonuçları son basamaklarda küçük farklar gösterebilir.
- macOS'ta XGBoost için `libomp` gerekebilir (`brew install libomp`).
- Sağlamlık notebook'u, `outputs_tekrar/tekrar_sonuclari.csv` varsa 30 tekrarı yeniden hesaplamaz, bu dosyayı okur. Baştan hesaplamak için dosyayı silin; bu işlem uzun sürebilir.

## Veri sızıntısına karşı önlemler

- Eksik değer doldurma, log dönüşümü, ölçekleme ve kodlama bir `ColumnTransformer` + `Pipeline` içinde yalnızca eğitim verisine `fit` edilir; validation ve test yalnızca `transform` edilir.
- Hiperparametreler eğitim kümesinde 5 katlı tabakalı çapraz doğrulamayla, model seçimi validation kümesiyle yapılır; test kümesi en sonda bir kez kullanılır.
- Tanıyı dolaylı olarak ele verebilecek sütunlar (başvuru kaynağını gösteren `referral`, hangi testin istendiğini gösteren `*_measured` sütunları ve hekimin ön şüphesini gösteren `query_*` sütunları) modelden çıkarılmıştır; gerekçeler notebook'ta açıklanmıştır.

## Veri

UCI Machine Learning Repository, Thyroid Disease (Garvan Enstitüsü; J. Ross Quinlan), CC BY 4.0:
https://archive.ics.uci.edu/dataset/102/thyroid+disease

## Sınırlılık

Etiketler büyük olasılıkla modele girdi olan hormon ölçümlerine dayanmaktadır. Sonuçlar klinik kullanım için değildir.

## Yapay zekâ kullanımı

Kodun geliştirilmesinde Claude (Claude Code) kullanılmıştır. Ayrıntılı beyan raporlarda yer almaktadır.
