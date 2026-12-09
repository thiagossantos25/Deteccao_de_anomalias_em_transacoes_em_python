Detecção de fraude em transações de cartão de crédito, com foco na classe de fraude. A base tem 284.807 transações, das quais apenas 492 (0,17%) são fraude.

Dataset (lido direto pelo link, não está neste repositório): https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv

Notebook: detecta_fraude.ipynb

1. O problema e por que o desbalanceamento muda a avaliação

Com 0,17% de fraude, um modelo que responde "não é fraude" para tudo tem acurácia de 99,83% e não detecta nenhuma fraude. Por isso a acurácia não é usada para escolher modelo. As métricas aqui são:

Recall da fraude: de todas as fraudes reais, quantas o modelo encontrou.
Precisão da fraude: das transações marcadas como fraude, quantas eram fraude. Baixa precisão significa cliente legítimo bloqueado.
F1 da fraude: média harmônica das duas.
PR-AUC: área sob a curva precisão x recall. Em base desbalanceada, é mais informativa que a ROC-AUC.

2. Preparação dos dados
Amount recebeu log1p, porque a distribuição é muito assimétrica.
Amount original foi removido para não duplicar informação.
Split treino/teste de 70/30 com stratify, mantendo a proporção de fraude nos dois.
Padronização (StandardScaler) dentro de um Pipeline, ajustada só no treino.

3. Comparação entre modelos

Modelos testados: regressão logística (baseline), Random Forest com class_weight='balanced' e XGBoost com scale_pos_weight.

4. Limiar de decisão e explicação

Testei os limiares 0,1, 0,3, 0,5 e 0,7 antes de escolher. O padrão de 0,5 não foi aceito sem verificação.

O GridSearchCV buscou hiperparâmetros pelo recall e registrou a precisão de cada combinação, para mostrar o custo do recall.

O SHAP mostrou quais variáveis mais empurraram as decisões do modelo e o que pesou numa fraude específica.

5. O que mudei em relação ao que a Expert fez


