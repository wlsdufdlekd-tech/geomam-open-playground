# 검암 OPEN 놀이터 (인천검암초등학교) — GitHub Pages 배포 패키지

이 폴더는 `index.html`과 `videos/` 폴더를 분리하여 **GitHub Pages**에서 용량 걱정 없이 고화질 시범 영상을 빠르게 스트리밍할 수 있도록 구성한 배포 패키지입니다.

## 포함된 폴더 구성
- `index.html` — 검암 OPEN 놀이터 메인 웹앱 (경량화 완료, 실천 인증 사진 얼굴 자동 모자이크 포함)
- `videos/intro.mp4` — 검암초 3D 아바타 고화질 소개 영상 (자막 포함)
- `videos/vid_*.mp4` — 49개 놀이 시범 영상 (뻐꾸기술래·달팽이놀이·세계놀이 몰키·진화 가위바위보·가가볼 고화질 AI 시범 영상 반영)
- `.nojekyll` — GitHub Pages 정적 파일 즉시 서빙용 설정 파일

## 3D 캐릭터 모델 (`models/`)
- `models/geomam-character.glb` — 3D 공간 탭에서 3인칭으로 산책·달리기하는 검암초 캐릭터 리깅 모델(3.17MB). v3 형상(Tripo H2.5)을 46,000면으로 경량화하고 정면·옆면·뒷면 시트를 xatlas UV로 투영 베이킹한 외형·텍스처(2048² 베이스컬러 JPEG, NORMAL 포함, 발바닥 y=0·정면 +Z·높이 1.0 단위)는 그대로 유지하고, **인간형 관절 19개(Hips·Spine·Chest·Neck·Head·좌우 Shoulder/Arm/ForeArm/Hand·UpLeg/Leg/Foot)와 스킨 웨이트, `Idle`(2.4s 루프)·`Walk`(1.0s 루프, v2)·`Run`(0.6667s 루프, v3)·`Jump`(0.85s)** 스켈레톤 애니메이션 클립을 담았습니다. 정지 자세(메시·UV·법선·인덱스·텍스처)와 Idle·Walk·Jump 클립은 이전 버전과 바이트/픽셀 단위로 동일합니다.
  - **Walk v2**: 2-bone IK 다리 + 발뒤꿈치→발끝 롤링(접지한 발이 일정한 보폭 속도로 뒤로 밀려 미끄러짐 없음), 무릎 쿠션, 팔을 몸 옆으로 내리고 팔꿈치 22~35° 굽힘, 상하 바운스 약 ±18mm(35.7mm), 골반·어깨 반대 회전, 몸통 4° 앞 기울기. 한 주기 보폭 0.632(모델 단위).
  - **Run v3**: 0.6667s 루프(48fps·33키, 위상 0≡1 완전 일치) — 가슴 18~19°·머리도 11~13° 앞으로 기울고, 상하 바운스 54.5mm(최저 중간입지 → 최고 체공 정점), 양발 체공 최대 38mm, 무릎 26.7~118.0°(뒤꿈치 접기→무릎 들어올리기), 발 피치 −8°→+40° 뒤꿈치→발끝 롤, 팔꿈치 70~98°·어깨 ±54° 스윙, 골반 ±10°/어깨 ±13.5° 역회전. 한 주기 보폭 0.88(모델 단위, 기존 0.625s 클립의 0.972에서 조정).
- `index.html`은 Three.js r128 + CDN `GLTFLoader`(+ `SkeletonUtils.clone`으로 스킨 메시 복제)로 이 파일을 불러오고, `THREE.AnimationMixer` 상태 머신으로 **공중=`Jump` → 달리기 이동 중=`Run` → 걷기 이동 중=`Walk` → 정지=`Idle`**을 크로스페이드(0.16~0.22s)합니다. 걷기↔달리기 전환은 두 클립의 같은 위상(0 = 왼발 착지)을 이어받아 0.18s 크로스페이드로 리듬만 바뀝니다. 이동 속도는 걷기 1.0(운동장 1.15)/s, 달리기는 `Shift` 키를 누르거나 3D 화면 아래 **[달리기 (Shift)]** 토글 버튼(모바일·PC 공용)으로 걷기의 1.7배(1.7/s)가 되고, 클립의 `timeScale`을 실제 이동 속도 ÷ (보폭 × 캐릭터 스케일 ÷ 클립 길이)로 맞춰 발이 땅에서 미끄러지지 않습니다(걷기 1.318, 달리기 1.073). 로딩 중이거나 파일을 불러오지 못하면 기존 절차적 캐릭터가 그대로 폴백으로 표시됩니다.

## GitHub Pages 1분 배포 방법
1. [GitHub](https://github.com)에 로그인해 새 저장소(Repository)를 만듭니다 (예: `geomam-open-playground`, **Public** 선택).
2. 압축을 푼 이 폴더 안의 **모든 파일과 `videos` 폴더**를 저장소에 업로드(Add file → Upload files)하고 **Commit changes**를 누릅니다.
3. 저장소 상단 **Settings → Pages**로 이동합니다.
4. **Build and deployment → Source**를 `Deploy from a branch`로 두고, Branch를 `main` / `/(root)`로 선택한 뒤 **Save**를 누릅니다.
5. 1~2분 뒤 표시되는 주소(`https://내아이디.github.io/geomam-open-playground/`)로 접속하면 바로 실행됩니다!

## 새 놀이 시범 영상 추가/교체 방법
앞으로 새로 만드는 놀이 시범 MP4 파일은 파일명만 해당 놀이 키(예: `vid_kkangtong.mp4`, `vid_gen_egg_tictactoe.mp4`)에 맞춰 `videos/` 폴더에 덮어쓰기 업로드하면 코드 수정 없이 바로 반영됩니다.
