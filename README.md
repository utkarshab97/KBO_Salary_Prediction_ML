# ⚾ KBO 투수 연봉 예측: '철완' 최동원이 현대 야구에서 뛴다면?

## 🥅 프로젝트 개요 (Overview)
1980년대 레전드 투수와 2010년대(현대) 투수의 성적 데이터를 대조 분석하여, 화폐 가치(CPI)와 시대별 가치 차이를 보정한 머신러닝 모델 개발했습니다.

## 0. 🧠 도메인 리서치 (Domain Knowledge)
- 야구 지식이 전무한 상태에서 프로젝트를 시작하여, KBO 리그 역사, 연봉 산정 체계, 주요 지표(ERA, WPCT, IP 등)를 선제적으로 학습.
- 데이터 분석가로서 새로운 도메인에 빠르게 적응하고 데이터를 해석하는 역량을 입증함.

## 1. 🛠 기술 스택 및 알고리즘 (Tech Stack & Algorithms)
- **Model:** `RandomForestRegressor`
- **Optimization 및 Validation:** `GridSearchCV`, `K-Fold Cross Validation`
- **Analysis & Visualization Libraries:** Pandas, Numpy, Scikit-learn, Matplotlib, Seaborn, SHAP, Selenium, BeautifulSoup4

## 2. ⚙️ 핵심 로직 및 데이터 파이프라인 (Methodology)
본 프로젝트는 단순한 예측을 넘어, 40년의 시차를 극복하기 위해 다음과 같은 3단계 로직을 설계했습니다.

### Phase 1: 데이터 표준화 및 CPI 보정 (Data Normalization)
- **시계열 통합:** 2015년부터 2020년까지 6개년의 KBO 투수 데이터를 수집.
- **화폐 가치 통일:** 2015~2020년 연봉 데이터를 디음 수학적 수식을 사용하여 **소비자물가지수(CPI) 기준으로 2020년 화폐 가치로 일괄 전환**: $Value_{2020}\;=\;Value_{Year\;n}\;x\;(\frac{2020\;CPI}{Year\;n\;CPI})$. 이를 통해 서로 다른 연도의 연봉을 동일한 경제적 척도에서 비교할 수 있는 환경을 구축.

### Phase 2: 현대 야구 연봉 결정 모델 구축 (Model Training)
- **학습 데이터:** CPI 보정이 완료된 2015-2020년 통합 데이터를 학습 데이터셋으로 사용.
- **알고리즘:** RandomForestRegressor와 GridSearchCV, K-Fold CV를 결합하여 최적의 하이퍼파라미터를 도출.
- **목적:** 현대 야구의 '성적 대비 연봉' 상관관계 모델 구축.

### Phase 3: 전설적 기록의 현대적 가치 투영 (Inference)
- **입력 데이터:** 1980년대 최동원 선수의 개별 기록을 학습된 모델에 대입.
- **최종 산출:** 80년대 기록을 2020년의 연봉 체계와 화폐 가치 기준에 투영하여 예상 연봉 산출.
  
## 3. 📊 중요 시각화 분석 및 인사이트 (Important Visualizations & Insights)
### 1. 변수 간 상관관계 및 다중공선성 확인 (Correlation Heatmap)
![Correlation Heatmap](./images/heatmap.png)
- **인사이트:** 독립 변수들 간의 강한 선형 관계(W-WPCT 등)에도 불구하고 타겟 변수인 연봉과는 뚜렷한 선형성이 관찰되지 않았습니다. 이는 변수 간의 복합적인 상호작용을 학습할 수 있는 **비선형 모델(RandomForest)** 의 필요성을 입증합니다.

### 2. 모델 성능 검증 (Actual vs. Predicted)
![Actual vs. Predicted](./images/actual_vs_predicted.png)
- **인사이트:** 테스트 데이터 기준 예측 분포를 시각화하여 모델의 신뢰도를 확인했습니다. **$R^2$ (0.167)** 는 KBO 연봉 결정의 비경기적 요소(FA, 연차 등)를 제외한 **'순수 실력 가치'** 를 설명합니다.

### 3. 오차 분포 분석 (Residual Plot)
![Residual Plot](./images/residual_plot.png)
- **인사이트:** 잔차 그래프 우측에서 관찰되는 하락 패턴은 **영향점(Influential Point)** 이 회귀 직선의 기울기를 일부 왜곡하고 있음을 시사합니다. 이는 소수의 초고액 연봉자나 이례적인 성적을 거둔 데이터가 전체 모델에 미치는 영향을 보여주며, 향후 이상치(Outlier) 처리를 통한 모델 고도화의 근거가 됩니다.

### 4. 피처 기여도 분석 (SHAP Summary Plot)
![SHAP Summary Plot](./images/shap_summary.png)
- **인사이트:** SHAP 분석 결과, 모델은 단순 승수보다 이닝(IP), 탈삼진(SO), ERA에 더 높은 가치를 부여합니다. 방어율(ERA)과 이닝(IP)이 연봉에 가장 큰 영향을 미쳤다는 것으로 보이고, 현대 야구의 '이닝 이터(Inning Eater)' 중시 경향과 (선수의 내구성과 구위를 중시하는 현대 야구의 트렌드와) 일치합니다.

### 5. 레전드 vs 현대 리그 평균 비교 (Radar Chart)
![Radar Chart](./images/radar_chart.png)
- **인사이트:** 1984년 최동원의 기록을 현대 평균과 대조 시, 모든 지표에서 압도적 우위를 점합니다. 이러한 통계적 희소성이 모델에서 고액 연봉으로 환산되는 핵심 이유입니다.

## 4. 🏆 분석 결과 (Analysis Results)
### 1986년 vs 1984년: 승리보다 실점 억제력
- **1986년 (ERA 1.55): 약 11.18억 원 예측**
- **1984년 (27승, ERA 2.40): 약 9.26억 원 예측**
- **인사이트**: 현대 야구 연봉 산정 모델은 단순한 다승 기록보다 **실점 억제력(ERA)** 에 더 높은 가치를 부여합니다. 27승을 거둔 1984년보다 압도적인 효율성을 보여준 1986년의 가치가 더 높게 산출된 점이 이를 증명합니다. 이는 최동원 선수가 단순히 많이 던진 선수를 넘어, 현대적 관점에서도 **'가장 효율적인 에이스'** 였음을 의미합니다.
### 현대적 가치 환산
- 예측된 11.18억 원은 모델 학습 데이터인 2020년 기준 상위 20위권 에이스급 연봉이며, 2026년 현재 시장 가치로 환산 시 약 15억~18억 원 수준의 슈퍼스타 계약에 해당합니다.

## 5. 💻 데이터 및 재현성 (Data & Reproducibility)

### 1. 하이브리드 데이터 수집 전략 (Hybrid Data Collection)
본 프로젝트는 웹 사이트별 보안 정책과 기술적 환경에 맞춰 최적화된 수집 방식을 선택했습니다.
- **성적 데이터 (Fully Automated):** [KBO 공식 기록실](https://www.koreabaseball.com/)에서 Selenium을 활용하여 1980년대 및 현대 투수 기록을 **완전 자동화 수집**했습니다.
- **연봉 데이터 (Semi-Automated):** Statiz 웹사이트의 최근 보안 업데이트(로그인 필수화, 봇 방지 설정 등)로 인해 기술적 제약이 발생했습니다. 
    - 초기에는 Selenium과 JavaScript 주입을 통한 완전 자동화를 시도했으나(Legacy 코드 v1, v2 참조), 데이터의 무결성과 사이트 정책 준수를 위해 **'수동 연도 선택 후 자동 데이터 추출'** 방식의 반자동 수집 프로세스를 구축했습니다.
    - 이는 기술적 한계에 부딪혔을 때, 데이터 신뢰도를 확보하기 위해 분석가가 내린 전략적 판단입니다.

### 2. 제공 데이터셋 설명 (4 CSV Files)
재현성을 위해 단계별 전처리 데이터 4종을 `data/` 폴더에 제공합니다.
1.  `salaries_80s_raw.csv` / `salaries_10s_raw.csv`: 수집된 연도별 원본 연봉 데이터.
2.  `kbo_80s_data_and_salaries.csv`: 80년대 성적과 연봉 통합본.
3.  **`kbo_10s_data_and_salaries.csv` (Main):** 2010년대 성적과 **CPI 보정 연봉**이 포함된 핵심 학습 데이터셋.

### 3. 실행 및 재현 안내
- 제공된 CSV 파일을 활용하면 별도의 크롤링 없이 즉시 모델 학습 및 결과 재현이 가능합니다.
- 상세한 기술적 시도(Legacy Code)는 `notebooks/` 폴더 내 v1, v2 파일에서 확인하실 수 있습니다.

## 6. 💡 인사이트, 결론 및 비즈니스 영향 (Insights, Conclusions, & Business Impact)
- 데이터 양보다 **분석 기획의 논리성(CPI 보정 및 시대 대조)** 에 집중하여 가치 보정이라는 목적을 달성했습니다.
- 배경지식이 없는 도메인에서도 리서치를 통해 변수를 선정하고 모델을 해석하는 도메인 적응형 분석 역량을 확보했습니다.
- **도메인 적응형 분석:** 생소한 야구 도메인에 대한 선제적 리서치를 통해 ERA, IP, WHIP 등 핵심 지표를 선정하고 분석에 활용하는 '빠른 도메인 습득력'을 입증했습니다.
- **데이터 기반 가치 산정:** 40년의 시차를 CPI 및 표준화(Standardization) 기법으로 보정하여, 과거의 성과를 현대적 가치로 환산하는 '시계열적 가치 평가' 프레임워크를 구축했습니다.
- **인사이트:** 최동원 선수의 성적은 현대 연봉 모델에서도 압도적인 수치를 기록했으며, 이는 뛰어난 퍼포먼스는 시대와 데이터 환경을 초월하여 보편적인 가치를 지님을 데이터로 증명한 사례입니다.

--
## **💻 실행 가이드 (How to Run)**

**1. 라이브러리 설치**
```bash
pip install -r requirements.txt
```

**2. 웹 크롤링 대신 CSV 사용**
- 웹 크롤링을 생략하려면 데이터 로드 섹션에서 제공된 `data/kbo_80s_data_and_salaries.csv`와 `data/kbo_10s_data_and_salaries.csv`를 바로 사용할 수 있습니다.

**3. 분석 실행**
- `KBO_Salary_Prediction_Final.ipynb`를 실행합니다.

--

## 📁 Project Structure
```text
.
├── KBO_Salary_Prediction_Final.ipynb        # (핵심) 크롤링 가이드, 전처리, 학습, 평가, 최동원 연봉 예측
├── README.md                                # 프로젝트 상세 설명서
├── requirements.txt                         # 프로젝트 실행을 위한 라이브러리 목록
├── .gitignore                               # Git 업로드 제외 설정 (API Key, 캐시 등)
├── images/                                  # README용 이미지 보관
│   ├── heatmap.png
│   ├── actual_vs_predicted.png
│   ├── residual_plot.png
│   ├── shap_summary.png
│   └── radar_chart.png
├── data/                                    # 단계별 데이터셋 보관
│   ├── salaries_80s_raw.csv                 # 80년대 연봉 원본 (Statiz 수집)
│   ├── salaries_10s_raw.csv                 # 2010년대 연봉 원본 (Statiz 수집)
│   ├── kbo_80s_data_and_salaries.csv        # 80년대 성적 + 연봉 통합 데이터
│   └── kbo_10s_data_and_salaries.csv        # (Main) 2010년대 성적 + CPI 보정 연봉 통합 데이터
└── notebooks/                               # 기술적 도전 기록 (Legacy)
    ├── v1_selenium_full_automation.ipynb    # 초기 Selenium 완전 자동화 시도 버전
    └── v2_statiz_automation_attempt.ipynb   # JavaScript 주입 등 보안 우회 시도 버전
```