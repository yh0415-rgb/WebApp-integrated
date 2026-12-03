# 웹 & 모바일 애플리케이션 실습 포털

서울 길찾기, 지역별 날씨, 경복궁 문화유산 탐방 앱 **3개의 HTML 애플리케이션**을 한 화면에서 실행할 수 있도록 묶은 실습 포털입니다.
`index.html`이 메인 허브 역할을 하며, GitHub Pages에 올려 별도 서버 없이 바로 사용할 수 있습니다.

| 앱 | 한 줄 설명 | 주요 기술 |
|---|---|---|
| 🗺️ 서울 길찾기 · Google Maps | 장소 검색, 경로 안내, 브라우저 GPS 연동 | Google Maps JavaScript API, Geolocation, openrouteservice |
| ⛅ 지역별 날씨 & 예보 대시보드 | 현재 날씨·24시간 그래프·7일 예보 | Open-Meteo API, SVG 차트, LocalStorage |
| 🏯 경복궁 문화유산 탐방 앱 | 궁궐 소개, 영상·음악 재생, 사진 갤러리 | jQuery 1.11.1, jQuery Mobile 1.4.5 |

---

## 📁 폴더 구조

`index.html`의 링크 기준으로 아래와 같이 배치합니다.

```
repository-root/
├── index.html                       # 메인 포털 (3개 앱으로 연결)
├── README.md
├── SeoulNavigation/
│   └── Seoul_GoogleMaps_GPS_Navigation.html
├── Weather/
│   └── weather-app-integrated.html
└── Kyungbok/
    ├── Gyeongbokgung.html           # 경복궁 앱 본문
    ├── style.css                    # 경복궁 앱 스타일
    ├── assets/                      # 홈 이미지(scene-01.jpg) 등
    └── imges/                       # 갤러리 사진, 영상, 음악 (폴더명 imges 주의)
```

> 💡 업로드한 `Gyeongbokgung_1.html`은 `Kyungbok/Gyeongbokgung.html`로 이름을 바꿔 배치하세요.

---

## 🏠 index.html — 실행 허브

- 3개 앱을 카드 형태로 보여주고 **바로 실행** / **새 탭 ↗** 버튼을 제공합니다.
- 반응형 그리드 레이아웃이며 시스템 설정에 따라 **라이트/다크 모드**가 자동 적용됩니다.
- 외부 라이브러리 없이 HTML + CSS만으로 구성되어 있습니다.
- 하단에 GitHub Pages 배포 시 확인 사항을 안내하는 박스가 있습니다.

---

## 🗺️ 1. 서울 길찾기 · Google Maps

**파일:** `Seoul_GoogleMaps_GPS_Navigation.html`

Google Maps 스타일의 좌측 패널 + 지도 화면으로, 서울 지역 장소 검색과 경로 안내를 제공하는 단일 HTML 앱입니다.

### 주요 기능
- **이동 수단 4가지** 전환 (대중교통 / 자동차 / 도보 / 자전거)
- 출발지·도착지 입력, **출발·도착 바꾸기**, 빠른 장소 버튼
- 장소 검색 결과 목록과 경로 후보 카드, 지도 위 경로(Polyline) 표시
- **브라우저 GPS 연동**: 현재 위치를 출발지로 사용, 위치 추적(실시간 `watchPosition`) 켜기/끄기
- **API 설정 창**에서 Google Maps 키와 openrouteservice 키 입력
- 한국에서 Google이 자동차·도보·자전거 경로를 제공하지 않는 경우, **openrouteservice(OpenStreetMap 기반)** 경로를 지도에 겹쳐 표시
- 지도를 불러오지 못할 때는 Google 지도 웹 링크로 열 수 있는 대체 경로 제공

### 사용 방법
1. 앱을 열고 좌측 메뉴의 **API 설정**을 엽니다.
2. [Google Cloud Console](https://console.cloud.google.com/google/maps-apis/overview)에서 발급한 **Maps JavaScript API 키**를 입력합니다.
3. (선택) 자동차·도보·자전거 경로가 필요하면 [openrouteservice](https://openrouteservice.org/dev/) 키를 입력하고 좌표 전송 동의에 체크합니다.
4. 출발지와 도착지를 입력하고 **길찾기**를 누릅니다.

### 주의사항
- API 키는 코드에 포함되어 있지 않으며, **현재 탭의 `sessionStorage`에만** 저장됩니다.
- 브라우저용 키는 노출될 수 있으므로 Google Cloud에서 **HTTP 리퍼러**와 **API 사용 제한**을 반드시 설정하세요.
  - 로컬 테스트: `http://localhost:5500/*`, `http://127.0.0.1:5500/*`
  - 배포: `https://본인아이디.github.io/*`
- **GPS는 HTTPS 또는 localhost에서만** 동작합니다. (GitHub Pages는 HTTPS이므로 사용 가능)
- openrouteservice 경로는 실시간 교통을 반영하지 않습니다.

---

## ⛅ 2. 지역별 날씨 & 예보 대시보드

**파일:** `weather-app-integrated.html`

학습용 모의 데이터와 실제 **Open-Meteo API**를 전환하며 사용하는 반응형 날씨 앱입니다.

### 주요 기능
- **데이터 모드 전환**: 모의 데이터 ↔ Open-Meteo API (기본값은 모의 데이터)
- 지역 선택 메뉴 (모의 데이터: 서울·부산·제주·대전)
- 현재 기온·날씨 상태·최고/최저 기온·습도(막대)·풍속·체감온도
- **24시간 기온·강수확률 SVG 그래프** (좁은 화면에서는 가로 스크롤)
- 시간별 예보 카드, **7일 예보** (일별 최저/최고 범위 막대)
- **도시 이름 검색**(Geocoding API), 위도·경도 직접 입력, **📍 현재 위치** 조회
- **즐겨찾기**(최대 10개)와 **°C / °F 단위 전환**을 `localStorage`에 저장
- API 응답 대기 제한(10초) 및 오류 상태 배너 표시
- 라이트/다크 모드 자동 적용, 노치·시스템 영역을 피하는 모바일 대응

### 사용 방법
1. 별도 API 키는 필요 없습니다.
2. 실제 날씨를 보려면 **Open-Meteo API** 버튼을 누른 뒤 도시를 검색하거나 좌표를 입력합니다.

### 참고
- 모의 데이터 모드의 수치는 **학습용 샘플이며 실제 날씨가 아닙니다.**
- 날씨 데이터 출처: [Open-Meteo](https://open-meteo.com/)

---

## 🏯 3. 경복궁 문화유산 탐방 앱

**파일:** `Gyeongbokgung.html` (업로드 원본명: `Gyeongbokgung_1.html`, 제목: *STEP 03*)

jQuery Mobile 1.4.5 기반의 **다중 페이지(Multi-page) 모바일 웹 앱** 실습입니다.

### 화면 구성
| 페이지 | 내용 |
|---|---|
| 홈 | 대표 이미지와 메뉴 목록 |
| 궁궐 소개 | 접이식(collapsible) 목록으로 역사 등 정보 제공 |
| 경복궁 영상 | 유튜브 임베드 + 로컬 MP4 영상 |
| 궁궐 테마 음악 ① / ② | `audio` 플레이어 |
| 경복궁 갤러리 | 12장 썸네일 → 클릭 시 원본 사진 팝업과 캡션 |
| 재생 안내 | 미디어 재생 관련 도움말 |

### 구현 포인트
- 페이지를 이동하면 **재생 중인 audio / video / 유튜브가 자동 일시정지**
- 새 미디어를 재생하면 **다른 미디어는 자동 정지** (동시 재생 방지)
- 갤러리 팝업은 **이벤트 위임**으로 처리하고, 이미지가 화면을 벗어나지 않도록 크기를 자동 제한
- 팝업을 닫으면 이미지 `src`를 비워 다음 열기 때 이전 사진이 깜빡이지 않도록 처리
- jQuery 1.11.1 → jQuery Mobile 1.4.5 순서로 CDN 로드 (인터넷 연결 필요)

---

## 🚀 로컬에서 실행하기

1. 저장소를 내려받습니다.
2. VS Code의 **Live Server** 확장으로 `index.html`을 엽니다. (기본 주소 `http://127.0.0.1:5500`)
3. 카드를 눌러 각 앱을 실행합니다.

> 서울 길찾기 앱의 GPS 기능은 `file://`이 아닌 `localhost` 또는 HTTPS 주소에서 동작합니다.

## 🌐 GitHub Pages 배포하기

1. GitHub에 저장소를 만들고 위 **폴더 구조**대로 파일을 업로드합니다.
2. 저장소 **Settings → Pages**에서 Source를 `Deploy from a branch`, 브랜치를 `main`(폴더 `/root`)으로 지정합니다.
3. 잠시 후 `https://본인아이디.github.io/저장소명/` 주소로 접속합니다.
4. 서울 길찾기 앱의 Google API 키에 위 주소를 **HTTP 리퍼러**로 등록합니다.

---

## ⚠️ 알려진 이슈 및 점검 사항

- **경복궁 앱 경로가 섞여 있습니다.** 이미지·미디어가 아래처럼 서로 다른 경로를 사용하므로 배포 전에 통일하세요.
  - `./assets/...`, `../assets/...`, `imges/...`, `imges\...`
- **역슬래시(`\`) 경로 수정 필요**: `imges\HAECHI.mp3`, `imges\kysong.mp4`, `imges\경회루.webp`는 Windows 외 환경(GitHub Pages 등)에서 깨질 수 있으므로 `imges/...`로 바꾸세요.
- 폴더명이 `images`가 아닌 **`imges`**(오타처럼 보이는 이름)입니다. 파일을 옮길 때 HTML 경로와 반드시 일치시키세요.
- `style.css`와 이미지·영상·음악 파일은 HTML과 **함께 업로드**해야 정상 표시됩니다.
- GitHub Pages는 **대소문자를 구분**합니다. (`Gyeongbokgung.html` ≠ `gyeongbokgung.html`)
- 한글 파일명(예: `광화문.jpg`)은 환경에 따라 불러오지 못할 수 있으니, 문제가 있으면 영문 이름으로 바꾸세요.

---

## 🧰 사용 기술

- HTML5 / CSS3 / Vanilla JavaScript
- Google Maps JavaScript API (Places, Routes), openrouteservice, Geolocation API
- Open-Meteo Forecast / Geocoding API
- jQuery 1.11.1, jQuery Mobile 1.4.5
- Web Storage (`localStorage`, `sessionStorage`)

## 📌 안내

- 본 프로젝트는 **모바일·웹 애플리케이션 학습용 실습 결과물**입니다.
- 경복궁 앱의 시각 자료는 교육용 예시 이미지입니다.
- 외부 API와 라이브러리는 각 서비스의 이용 약관을 따릅니다.
