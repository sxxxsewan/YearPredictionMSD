# Year Prediction MSD – Neural Network Regression

Простая нейронная сеть на PyTorch для предсказания года выпуска песни по 90 аудио-признакам из датасета Million Song Dataset

## Что в проекте

- Загрузка и подготовка датасета с UCI Machine Learning Repository
- Полносвязная нейронная сеть (MLP) с несколькими скрытыми слоями
- Обучение с MSE Loss и Adam-оптимизатором
- Визуализация обучения: график loss по эпохам
- Использование tqdm для прогресс-бара
- Сохранение воспроизводимости (seed)

## Датасет

**YearPredictionMSD**  
Источник: https://archive.ics.uci.edu/ml/datasets/YearPredictionMSD  

- 515 345 треков  
- 90 признаков (Timbre-коэффициенты)  
- Целевая переменная: год выпуска (1922–2011)  
- Задача: регрессия
