# starbucks-clone-page

> HTML, CSS, JavaScript를 활용해 제작한 스타벅스 웹페이지 클론 프로젝트

---

## 프로젝트 소개

스타벅스 공식 웹사이트를 분석하고 직접 구현한 클론 코딩 프로젝트입니다.  
단순한 복사가 아닌, 실제 사이트의 구조와 동작 방식을 이해하고  
**HTML/CSS/JavaScript** 만으로 동일한 사용자 경험을 구현하는 것을 목표로 했습니다.

---

## 사용 기술

| 분류 | 기술 |
|------|------|
| Frontend | HTML5, CSS3, JavaScript (ES6+) |
| 애니메이션 | GSAP 3 |
| 슬라이더 | Swiper.js |
| 스크롤 | ScrollMagic |
| 폰트 | Google Fonts (Noto Sans KR) |
| 영상 | YouTube IFrame API |

---

## 주요 기능

### 🗂 헤더 & 네비게이션
- 마우스 호버 시 드롭다운 메뉴 등장
- 서브메뉴 검색창 구현

### 🎞 Visual 섹션
- GSAP을 활용한 컵 이미지 등장 애니메이션
- 스크롤에 따라 요소가 움직이는 패럴렉스 효과

### 📢 공지사항 & 프로모션
- Swiper.js로 구현한 공지사항 슬라이더
- 프로모션 이미지 슬라이더 (이전/다음 버튼, 페이지네이션)
- 프로모션 영역 토글(접기/펼치기) 기능

### 🎬 YouTube 섹션
- YouTube IFrame API로 배경 영상 자동 재생
- 영상 위에 플로팅 아이콘 애니메이션

### 🔍 매장 찾기 섹션
- ScrollMagic으로 스크롤 감지
- 뷰포트 진입 시 텍스트/이미지 슬라이드인 애니메이션

### 🏅 리저브 메달
- CSS 3D transform으로 구현한 메달 뒤집기 효과

---

## 구현 포인트

- `Swiper.js` 슬라이더 커스텀 설정 (루프, 페이지네이션, 네비게이션)
- `GSAP` 타임라인으로 순차적 애니메이션 제어
- `ScrollMagic` 으로 스크롤 위치 감지 후 클래스 토글
- `YouTube IFrame API` 로 배경 영상 자동재생 및 음소거 처리
- `lodash` throttle로 스크롤 이벤트 성능 최적화

---

## 폴더 구조

```
starbucks-clone-page/
├── index.html        # 메인 HTML
├── main.js           # 메인 JavaScript
├── youtube.js        # YouTube API 로직
├── css/
│   └── main.css      # 전체 스타일
└── starbucks/        # 이미지 리소스
```

---

## 배운 점

- 실제 서비스 수준의 UI를 직접 분석하고 구현하는 경험
- 여러 외부 라이브러리(GSAP, Swiper, ScrollMagic)를 조합하는 방법
- 스크롤 이벤트 최적화 및 애니메이션 성능 관리
- YouTube API 등 외부 API 연동 방식 이해

---

## 개발자

**이유나** · 수원대학교 정보보호학과 4학년  
📧 eueu0815@naver.com  
🔗 [github.com/una7620](https://github.com/una7620)
