# Cloud-SENSE: YOLOv11 Tabanlı Otonom Bulut Analizi

Bu proje, uydu görüntüleri üzerinden bulut tiplerini analiz ederek güneş enerjisi santralleri için anlık verimlilik tahmini yapan bir Karar Destek Sistemi'dir.

## 🚀 Öne Çıkan Özellikler
- **Model**: YOLOv11s mimarisi ile %38.5 mAP test başarısı.
- **Analiz**: Bulutların kapladığı piksel alanını hesaplayarak % cinsinden yoğunluk tahmini.
- **Karar Destek**: "Kritik Verimsizlik" veya "Optimal Üretim" gibi somut operasyonel öneriler.

## 🛠️ Kullanılan Teknolojiler
- Python, Ultralytics (YOLOv11), Gradio, OpenCV, Roboflow.

## 📊 Performans
- **En Başarılı Sınıf**: 'Flower' (0.560 mAP).
- **Test Seti Ortalaması**: 0.379 mAP@0.5.

Modelin eğitim sürecindeki başarı metrikleri ve sınıf bazlı performans grafikleri:

<img src="images/BoxPR_curve.png" width="500">

## 🔍 Hata Analizi
Modelin hangi bulut türlerini birbiriyle karıştırdığını gösteren karmaşıklık matrisi:

<img src="images/confusion_matrix.png" width="500">

## 🖥️ Kullanıcı Arayüzü
Sistemin çalışma prensibini gösteren arayüz ekran görüntüsü aşağıdadır:

<img src="images/arayuz_goruntusu.png" width="750">
