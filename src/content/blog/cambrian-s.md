---
title: "Cambrian-S: Towards Spatial Supersensing in Video"
subtitle: 더 많은 데이터와 긴 Context만으로는 부족하다 — 긴 영상의 공간 인지와 Predictive Sensing
date: 2026-11-30
category: paper
readMinutes: 14
---

Shusheng Yang, Jihan Yang, Pinzhi Huang, Ellis Brown et al. (New York University, Stanford University), ICLR 2026 · [arXiv:2511.04670](https://arxiv.org/abs/2511.04670)

### 한 장 요약

* **문제**: 기존 Video MLLM은 긴 영상에서 공간 정보를 유지하기 어렵다.
* **아이디어**: VSI-SUPER로 평가 → VSI-590K로 학습 → **Predictive Sensing** 제안
* **결과**: VSI-Bench 67.5 달성, VSR 240분에서 Memory 적용 시 40.0

→ 논문이 하고 싶은 말은 한 문장으로 **"더 많은 데이터와 긴 Context만으로는 부족하다"**.

---

### Background

**[Video MLLM과 World Model]**

* Video MLLM: 영상 → Frame Sampling → Vision Encoder → LLM. **관측을 바탕으로 질문에 답함.**
  * 예: 지금 화면에 무엇이 보이는가?
* World Model: 관측 → 내부 상태 표현 → 상태 갱신 및 예측. **보이지 않는 상태와 미래를 추론.**
  * 예: 화면에서 사라진 의자는 지금 어디에 있는가?

**[영상 이해에서 공간 인지로]**

* 영상은 변화하는 3D 세계를 연속적으로 관측한 결과임.
* 저자들은 **Spatial Supersensing**을 언어 이해부터 World Modeling까지 이어지는 5단계로 정의함.

![](./cambrian-s/fig1-stages.webp)

Figure 1. From pixels to predictive mind

* 단계별로 질문을 바꿔 보면 이해가 쉬움.
  * Semantic Perception: 화면에 무엇이 보이는가?
  * Streaming Event Cognition: 사람이 어떤 행동을 했는가?
  * Spatial Cognition: 카메라가 돌아서도 의자는 어디에 있는가?
  * Predictive World Modeling: 다음에 무엇이 보일 것인가?
* BUT, 기존 Benchmark는 주로 앞 단계, 즉 의미와 사건 이해를 평가함.

**[모든 질문에 직접적인 시각 입력이 필요한 것은 아니다]**

* Cambrian-1에서 동일한 질문에 대해 입력 조건만 바꿔 가며 진단함.
  * 여러 프레임 제공 / 가운데 프레임만 제공 / 프레임 caption만 제공 / 프레임 제공하지 않음

![](./cambrian-s/fig2-visual-dependence.webp)

Figure 2 (j). 여러 프레임을 줬을 때와 Caption만 줬을 때의 성능 차이

* VideoMMMU, EgoSchema, VideoMME: Caption이 더 유리
* VSI-Bench, MVBench, HourVideo, Tomato: 영상이 더 유리

  → Benchmark마다 시각 입력에 의존하는 정도가 다름. 영상을 "봐야만" 풀 수 있는 문제는 생각보다 적다.

* 단, Caption도 시각 정보를 담고 있기 때문에 이 결과가 공간 추론의 직접 증거는 아님.

**[VSI-Bench: 실제 공간을 이해하는가?]**

![](./cambrian-s/fig3-videomme-vs-vsibench.webp)

Figure 3. VideoMME와 VSI-Bench의 질문 비교

* VideoMME: 영상과 관련된 지식 질문
* VSI-Bench(Yang et al., CVPR 2025): 관측한 공간의 객체 수, 방향, 거리 등을 질문
* 한계: **짧은 단일 공간 영상** 중심

  → 긴 시간 동안 여러 공간을 돌아다니며 쌓이는 공간 인지를 평가할 Benchmark가 없음.

### Purpose

1) Spatial Supersensing을 정의하고, **장시간 평가 Benchmark(VSI-SUPER)** 를 제안
2) VSI-590K와 **Cambrian-S**로 기존 방식(데이터 스케일링)의 성능과 한계를 확인
3) 그 한계를 넘기 위한 방향으로 **Predictive Sensing** 제안

---

### Method

**[VSI-SUPER: Recall & Count]**

* **VSR (Recall)**: 이상 물체(ex. 곰인형)가 등장한 위치와 순서를 기억하는 과제. 영상 길이 10–240분.
  * 프레임을 편집해 원래 없던 물체를 넣고, 다른 영상들과 무작위로 이어 붙여 길이를 늘림.

![](./cambrian-s/fig4-vsr.webp)

Figure 4. VSR 구성 과정과 질문 형식

* **VSC (Count)**: 여러 공간에서 관측한 객체의 누적 개수를 계산하는 과제. 영상 길이 10–120분.
  * Room-tour 영상을 연결해 평가 길이를 확장.
  * ex. 방마다 의자가 3 / 1 / 16개라면 누적 정답은 3 → 4 → 20.

![](./cambrian-s/fig5-vsc.webp)

Figure 5. VSC 개요

* VSR은 Accuracy(4지선다), VSC는 MRA로 채점.

  +) MRA(Mean Relative Accuracy): 여러 상대 오차 허용 기준에서 정답 여부를 평균한 점수.

**[기존 모델의 한계: 긴 Context로도 부족하다]**

| Model | VideoMME | VideoMMMU | VSI-Bench | VSR 60분 | VSR 120분 | VSC 60분 | VSC 120분 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Gemini-2.5-Flash | 81.5 | 79.2 | 45.7 | 41.5 | Out of Ctx. | 10.9 | Out of Ctx. |

Table 1. Gemini-2.5-Flash 결과 (Out of Ctx.는 0점이 아니라 Context 한도 초과)

* 일반 영상 평가는 높음: VideoMME 81.5 / VideoMMMU 79.2
* VSI-SUPER 60분: VSR 41.5 / VSC 10.9
* 120분: Context 한도(약 105만 Token) 초과

![](./cambrian-s/fig6-gemini-vsc.webp)

Figure 6. VSC에서 Gemini-2.5-Flash의 예측값과 정답

* 실제 객체 수가 늘어도 예측값은 거의 늘지 않음.

  → Context에 다 들어가는 길이에서도 "쌓아서 세는" 것 자체를 못하고 있음.

**[공간 추론은 데이터가 부족해서 어려운가?]**

* 저자들이 먼저 확인하는 것은 가장 단순한 가설임: **데이터 부족 가설**.
* 데이터 부족 가설 → VSI-590K 구축 → Cambrian-S 학습 → VSI-Bench(짧은 영상의 공간 추론) / VSI-SUPER(장시간 영상의 공간 인지)에서 각각 평가
* 즉, 공간 데이터로 기존 방식의 성능을 끌어올릴 수 있는 만큼 끌어올린 뒤에 어디서 막히는지를 보겠다는 설계.

**[VSI-590K: 학습용 공간 추론 QA]**

![](./cambrian-s/fig7-vsi590k.webp)

Figure 7. VSI-590K 데이터 구축 파이프라인

* 실제 영상 354,056 / 시뮬레이션 196,866 / Pseudo-annotation 39,745
* 3D Annotation이 있는 데이터는 그대로 활용하고, Annotation이 없는 웹 영상은 객체 검출, 분할과 3D 정보 추정으로 QA를 생성.
* 12개 질문 유형, 3개 그룹
  * Configuration: 의자는 책상의 어느 방향에 있는가?
  * Measurement: 두 객체 사이의 거리는 얼마인가?
  * Spatiotemporal: 어떤 객체가 먼저 등장했는가?

**[Cambrian-S: 기존 MLLM의 4단계 학습]**

![](./cambrian-s/fig8-training.webp)

Figure 8. Cambrian-S 학습 파이프라인

* 구조는 Cambrian-1을 따름: SigLIP2(Frozen) + MLP Connector + Qwen2.5(0.5B–7B)
* Stage 1–2: 이미지와 언어 정렬 및 Instruction Tuning
* Stage 3: 일반 영상 이해 학습 (CambrianS-3M)
* **Stage 4: 공간 QA와 일반 영상 데이터 혼합 학습**

---

### Experiment

**[공간 추론 QA 데이터 Ablation]**

![](./cambrian-s/table3-data-ablation.webp)

Table 3. VSI-590K 데이터 소스별 기여

* 전체 데이터를 혼합하면 VSI-Bench 28.5 → 63.2 (+34.7점)
* 실제 영상의 효과가 대체로 가장 큼.
* 단, 소스마다 데이터 양과 Annotation 품질이 다르기 때문에 "실제 영상이라서 좋다"고 단정하기는 어려움.

**[공간 특화 학습과 범용 성능의 Trade-off]**

![](./cambrian-s/table4-post-training.webp)

Table 4. Base Model과 학습 데이터 구성에 따른 결과

* Base Model 구성: A1(Alignment) → A2(+ Image IT, Cambrian-1) → A3(+ Video IT 429K) / A4(+ Video IT 3M)
* 일반 영상 학습이 충분한 Base Model일수록 공간 추론에 유리함.
* 공간 QA만 학습: VSI-Bench 69.2 / EgoSchema 55.2
* 일반 영상도 혼합: VSI-Bench 65.1 / EgoSchema 77.3

  → 공간 QA만 학습하면 VSI-Bench는 더 오르지만 범용 성능이 크게 떨어짐. 그래서 Stage 4에서 데이터를 혼합함.

**[Cambrian-S-7B, VSI-Bench 67.5 달성]**

![](./cambrian-s/table5-main.webp)

Table 5. 주요 MLLM과의 비교

* Gemini-2.5-Pro(51.5)보다 16.0점 높음.
* Debiased 평가에서도 59.9로 비교군 최고.
* 학습하지 않은 Route Planning에서도 41.8 달성.
* 단, Debiased에서 점수가 하락(67.5 → 59.9)한다는 것은 Language Prior의 영향이 섞여 있을 가능성을 시사함.

**[긴 영상 성능은 여전히...]**

| Eval Setup | VSR 10분 | 30분 | 60분 | 120분 | 240분 | VSC 10분 | 30분 | 60분 | 120분 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Uniform Sampling, 128F | 26.7 | 21.7 | 23.3 | 30.0 | 28.2 | 16.0 | 0.0 | 0.0 | 0.0 |
| FPS Sampling, 1FPS | 38.3 | 35.0 | 6.0 | 0.0 | 0.0 | 0.6 | 0.0 | 0.0 | 0.0 |

Table 7. VSI-SUPER에서의 Cambrian-S-7B 결과

* 1 FPS: VSR 38.3(10분) → 6.0(60분) → 0.0(120분)
* VSC는 10분에서도 0.6
* Uniform 128F(전체 영상에서 128개 Frame을 균등 추출)는 전체 영상 길이를 미리 아는 Offline 기준이라 Streaming 상황과는 다름.

→ VSI-Bench를 그렇게 끌어올린 모델이 VSI-SUPER에서는 거의 0점. 여기서 문제가 두 가지로 정리됨.

1) **Context / Memory limitation**: 계속 들어오는 관측을 모두 저장할 수 없음.
   * 근거: 120분 영상에서 Gemini-2.5-Flash는 Out of Ctx. (Table 1)
2) **Spatial generalization limitation**: 정보가 Context에 들어와도 누적 추론에 실패할 수 있음.
   * 근거: 10분 영상에서도 Cambrian-S의 VSC는 0.6 (Table 7)

---

### Predictive Sensing

**[LFP: 다음 Frame의 표현을 예측한다]**

![](./cambrian-s/fig9-lfp.webp)

Figure 9. Latent Frame Prediction(LFP) 학습 구조

* 학습 Stage 4에 **Latent Frame Prediction(LFP)** 학습을 추가.
* 별도 MLP Head(LFP Head)로 다음 Frame의 Latent Feature를 예측.
* 질문에 답하는 LM Head와 함께 학습.

**[Surprise: 예측과 실제 관측의 차이]**

![](./cambrian-s/fig9-surprise.webp)

Figure 9. 추론 시 Surprise 계산 (아래 빨간 박스는 발표 자료에서 덧붙인 설명)

* **Surprise** = 예측한 Feature와 실제 Feature의 Cosine Distance
* 이상 물체가 등장하거나 공간이 전환될 때 Surprise가 높아짐.
  * Novel object → 중요한 관측일 가능성 → 기억
  * Room change → 새로운 Event의 시작 가능성 → 영상 분절
* 인접 Frame 간 차이(얼마나 달라졌는가)가 아니라 **예측 오차(예상과 얼마나 다른가)** 라는 점이 핵심.

**[LFP 학습: QA와 예측을 함께 학습]**

L_total = L_IT + λ · L_LFP

* 기존 QA Loss에 LFP Loss(MSE + Cosine Distance)를 추가. λ는 LFP Loss의 가중치.
* VSI-590K 중 영상 데이터 290K를 LFP 학습에 활용.
* Vision Encoder는 Frozen.

| LFP loss coefficient | VSI-Bench | VideoMME | EgoSchema | Perception Test |
| --- | --- | --- | --- | --- |
| 0.0 (No LFP Loss) | 67.5 | 63.4 | 76.8 | 69.9 |
| **0.1** | 66.1 | 63.9 | 76.9 | 69.7 |
| 0.5 | 60.8 | 63.6 | 77.2 | 66.4 |
| 1.0 | 56.6 | 61.0 | 72.9 | 65.1 |

Table 16. LFP Loss 가중치에 따른 결과

* λ = 0.1: VSI-Bench 66.1 / λ = 1.0: 56.6

  → 예측 Loss를 키울수록 QA 성능이 떨어지기 때문에 0.1을 사용.

**[Surprise의 활용]**

* 앞에서 정리한 두 문제에 Surprise를 공통 제어 신호로 사용함.
  * 문제 1. Context / Memory → 무엇을 기억할 것인가? → **Memory Management** (VSR에서 검증)
  * 문제 2. Spatial Generalization → 어떻게 정보를 통합할 것인가? → **Event Segmentation** (VSC에서 검증)

**[VSR: 중요한 관측을 Memory에 남기기]**

![](./cambrian-s/fig10-memory.webp)

Figure 10. Surprise 기반 Memory 관리 구조

* Frame별 KV Cache에 Surprise를 부여.
* **Surprise-driven Compress**: 낮은 Surprise의 Frame은 2x downsampling 후 저장.
* **Surprise-driven Consolidation**: Memory Budget 초과 시 낮은 Surprise부터 삭제 또는 병합.
* 질문이 들어오면 Query와 유사한 Frame을 Top-K 검색.
* 삭제된 정보는 복구할 수 없음.

![](./cambrian-s/fig11-vsr-results.webp)

Figure 11. VSR에서의 Surprise 기반 Memory 성능 분석

* (a) Memory 적용: 45.0(10분) → 40.0(240분). 영상이 길어져도 거의 유지됨.
* (b) GPU Memory 사용량은 영상 길이와 무관하게 거의 일정.
* **(c) LFP 기반 Surprise가 단순 Frame 차이보다 높은 성능.**
* 단, 40%는 4지선다 Chance 25%보다 15%p 높은 수준. 높은 정확도는 아님.

**[VSC: 공간별로 나누어 센 뒤 합산]**

![](./cambrian-s/fig12-event-segmentation.webp)

Figure 12. Surprise 기반 Event Segmentation 구조

* Surprise로 공간 전환 시점을 감지.
* **Event Buffer에 쌓인 영상으로 구간별 답 생성.**
* Buffer 초기화 후 다음 구간 처리.
* 최종 답 = 구간별 Count의 합 (System-level 접근)

![](./cambrian-s/fig13-vsc-results.webp)

Figure 13 (a), (b). VSC 성능 분석

* (a) 10 / 30 / 60 / 120분: 40.6 / 42.0 / 35.0 / 34.0
* (a) 정답 경계(Oracle Segmentation, 실제 구간 경계를 제공한 비교 조건)를 사용하면 성능이 더 높음. 성능 상한에 해당.
* **(b) LFP 기반 Surprise가 단순 Frame 차이보다 전 구간에서 높은 성능.**

![](./cambrian-s/fig14-count-scaling.webp)

Figure 14. 객체 수에 따른 예측값 변화

* 실제 객체 수가 늘면 Cambrian-S의 예측값도 함께 증가함. (Gemini-2.5-Flash는 낮은 값에 머무름)
* 단, 구간별 합산 구조 자체가 예측값 증가를 유도했을 가능성이 있음.
  * 검증 방향: Segment별 오차 비교, 같은 객체 수를 서로 다른 Segment 수로 구성

![](./cambrian-s/fig13c-streaming.webp)

Figure 13 (c). Streaming 평가

* Streaming QA: 영상 중간 10개 시점에서 같은 질문을 반복. 시점마다 정답이 달라짐. (ex. 2 → 4 → 11 → 20)
* Cambrian-S: 10분 약 38%, 120분 약 28% MRA
* 비교 Live 모델(Gemini-2.5-Flash-Live, GPT-Realtime)은 15% 미만, 긴 영상에서 0에 근접.

**[기존 Long-video Memory와 비교]**

| 접근 | 주요 아이디어 | 대표 연구 |
| --- | --- | --- |
| Long Context | 더 많은 관측을 입력 | Gemini 계열 |
| Memory Compression | 관측을 압축하여 저장 | MovieChat (CVPR 2024) |
| Streaming Memory | 기억을 관리하고 필요한 정보를 검색 | Flash-VStream (ICCV 2025) |
| Predictive Sensing | 예측 오차를 정보 선택의 신호로 활용 | Cambrian-S (LFP) |

| Eval Setup | VSR 10분 | 30분 | 60분 | 120분 | 240분 | VSC 10분 | 30분 | 60분 | 120분 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MovieChat | 18.3 | 21.7 | 16.7 | 26.7 | 25.6 | 0.0 | 0.0 | 0.0 | 0.0 |
| Flash-VStream | 28.3 | 33.3 | 23.3 | 28.3 | 31.7 | 0.0 | 0.0 | 0.0 | 0.0 |
| **Ours** | 45.0 | 41.7 | 40.0 | 40.0 | 40.0 | 40.6 | 42.0 | 35.0 | 34.0 |

Table 17. 기존 Long-video 방법과의 비교

* VSR 240분: MovieChat 25.6 / Flash-VStream 31.7 / Ours 40.0
* 단, Flash-VStream의 Abstract Memory는 비교에서 제외되어 있음.

---

### Key point

* VSI-SUPER는 **짧은 영상 평가가 놓치는 문제**를 보여줌. 일반 영상 Benchmark에서 80점대인 모델도 60분 VSC에서는 10.9.
* 공간 QA 학습은 효과적이지만(VSI-Bench 67.5) **장시간 공간 인지는 별개의 문제**. 같은 모델이 VSI-SUPER에서는 거의 0점.
* Surprise 기반 Memory와 Event Segmentation은 초기 Proof-of-concept.
  * 무엇을 기억하고 어디서 끊을지를 "예측 오차"라는 하나의 신호로 정한다는 방향 제시에 가까움.

---

### Limitations and Suggestions

**[Limitation 1. Surprise = Important?]**

| | 질문 관련성 Low | 질문 관련성 High |
| --- | --- | --- |
| **Surprise High** | **불필요한 저장**: 갑작스러운 조명 변화, Camera Motion | 유용한 기억: VSR의 이상 물체 |
| **Surprise Low** | 압축 가능: 반복되는 배경 | **중요 정보 손실**: 질문에 필요한 평범한 의자 |

* Surprise가 높다고 질문에 중요한 정보인 것은 아니고, Surprise가 낮다고 필요 없는 정보인 것도 아님.
* VSR은 애초에 이상 물체를 묻는 과제이기 때문에 Surprise-driven 방식에 잘 맞음. 일반적인 기억 과제에서는 추가 검증이 필요.
* 실제로 후속 연구(Udandarao et al., Solving Spatial Supersensing Without Spatial Supersensing, [arXiv:2511.16655](https://arxiv.org/abs/2511.16655))의 NoSense는 SigLIP 기반 검색만으로 4시간 VSR에서 약 95%를 달성함. (단, 미래 질문을 사전에 활용)

**[Limitation 2. VSC에서 같은 공간을 다시 방문하면?]**

* Room A(A1, A2 → Count 2) → Room B(B1, B2, B3 → Count 3) → Room A 재방문(A1, A2 → Count 2)
  * Naive sum = 7 / Unique objects = 5
* 구간별 합산은 같은 객체를 중복으로 셀 수 있음.
* High Surprise가 새로운 공간을 뜻하지는 않음.
* 시간적으로 다른 Event가 공간적으로도 다른 장소라는 보장은 없음.

**[시간 기반 Memory에서 공간 기반 Memory로]**

![](./cambrian-s/vsc-repeat.webp)

VSC-Repeat (Udandarao et al.)

* 문제의 실험적 검증: **VSC-Repeat**
  * 같은 영상을 반복해도 실제 객체 수는 일정함.
  * 그런데 반복 횟수에 따라 Cambrian-S의 MRA는 42.0% → 20.6% → 3.6% → 0.0%로 무너짐.

  → VSC 성능이 공간 인지가 아니라 "구간마다 세서 더한다"는 Benchmark 특화 Shortcut에서 나왔다는 것.

![](./cambrian-s/cambrian-bev.webp)

Cambrian-BEV (Siddiqui et al., Thinking from Above, arXiv:2610.22700)

* 개선 방향: **Cambrian-BEV**
  * Depth와 Camera Pose로 공통 공간 좌표계에 Feature를 통합.
  * 동일 학습 조건의 Frame-token 모델 대비 VSI-Bench +8.5점, Visual Token 12.6배 감소.

→ **시간적으로 분리된 관측을 공간적으로 연결하는 Memory가 필요함.**

+) 관련 연구 방향: SLAM의 Loop Closure(재방문 장소 인식, ORB-SLAM3), 3D Scene Memory(관측을 공간 좌표에 연결, 3D-Mem)

### Personal Insight

* 예상이랑 달랐던 지점을 기억한다는 발상이 사람의 인지 방식과 닮았다는 점은 납득됨.
* Concept → Benchmark → Dataset → Model → Method로 이어지는 흐름도 읽기 좋았음.
* **다만** World Model, 범용 MLLM으로 깔아 둔 빌드업에 비해 결론은 Task-specific함..
  * VSR은 이상 물체, VSC는 방 전환이라는 과제 구조에 Surprise 활용법이 맞춰져 있음.
  * VSR에서 Memory Budget 실험도 없었음.
  * 그래서 쉽게 반박될 수 있는 논문이 아닌가... (실제로 VSC는 VSC-Repeat으로 곧바로 반박됨)
* VSR 실패 원인을 구분하지 않은 점이 실험의 다양성에 비해 아쉬움.
  * Forgetting(메모리에서 지워짐) / Not Retrieved(검색 안 됨) / Incorrect Reasoning(가져왔지만 추론 과정에서 오답)
