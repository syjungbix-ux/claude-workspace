# 📝 작업 기록 (progress)

> 한 일을 날짜별로 **아래에 계속 추가**해요. 지난 기록은 지우거나 고치지 않아요 (append-only).

---

## 2026-12-19
- `tasks/` 폴더 생성
- `tasks/todo.md` (할 일 체크리스트), `tasks/progress.md` (이 파일) 생성
- `SECURITY.md` 작성 — 키 노출 대응 7단계 + OpenRouter/Oracle SSH/WordPress별 안내 + 예방 수칙
- `README.md` 작성 — 폴더 구조, 파일별 역할, 매일 사용 흐름
- 참고: 작업 폴더가 OneDrive 안에 있어 자동 동기화됨 → `.env`는 OneDrive 밖에 두기로 권장
- VS Code 1.151.1 설치 (winget, 사용자 범위) → claude-workspace 폴더를 VS Code로 열어 왼쪽에 폴더 목록 표시
- VS Code에 Claude Code 확장 프로그램(anthropic.claude-code v2.1.353) 설치 → 왼쪽 탐색기 + Claude 대화 패널 구성
- 실제 사용 도구는 Antigravity IDE로 확인 → `antigravity-ide -r`로 claude-workspace 폴더를 안티그래비티 창에 열기
- `1.자료정리` 폴더 정리 완료: 백업 `1.자료정리_backup_20261219` 생성(해시 일치 확인) → images(png 4) / docs(md 1) / misc(cur 1)로 분류 이동, 덮어쓴 파일 없음
- 이메일 초안(거래처 일정 변경), IT 마케팅 자기소개서 초안(800자, resume_sample.pdf 기반) 작성 — 대화로만 전달, 파일 저장 없음
- `3.데이터분석하기/sample_sales.csv` 분석 → `sales_analysis_report.md` 새 파일로 저장 (이상치: ORD-2026-0059 매출 5,000,000원 vs 계산값 129,000원)
- 성북구 날씨·미세먼지 자동 저장 완성: `scripts/weather.ps1` (Open-Meteo, API 키 없음) → `weather.txt`에 매일 이어서 저장. 작업 스케줄러 `SeongbukWeather_0900` 등록(매일 09:00, 놓치면 켜질 때 실행). 직접 실행·스케줄러 테스트·실패 기록 테스트 확인. 미세먼지는 모델 예측값
- 날씨 스크립트 저장 위치를 `97.클로드\4.자동화 스크립트\`로 이동(복사): `weather.ps1`(출력 경로를 스크립트와 같은 폴더로 수정), `weather.txt` 기록 복사. 스케줄러 `SeongbukWeather_0900`이 새 스크립트를 실행하도록 변경, 테스트 성공(결과 코드 0). 옛 파일(`claude-workspace\scripts\weather.ps1`, `claude-workspace\weather.txt`)은 삭제하지 않고 남김
- 옛 중복 파일 삭제(요청): `claude-workspace\scripts\weather.ps1`, `claude-workspace\weather.txt` → 백업 `4.자동화 스크립트\_old_bak\*.bak`(해시 일치 확인) 후 삭제. 빈 `scripts` 폴더는 OneDrive 속성(ReadOnly/ReparsePoint)으로 삭제 거부됨 → 그대로 둠(비어 있음)
- 슬랙 연동: `weather.ps1` 수정(백업 `_old_bak\weather.ps1.pre-slack.bak`) — 환경변수 `SLACK_WEBHOOK_URL`(사용자 범위)이 있으면 슬랙으로도 전송, 실패해도 weather.txt 저장은 유지. 테스트 전송 "완료" 응답 확인. 🚨 웹훅 주소가 대화창에 노출됨 → 주소 재발급 권장(SECURITY.md 절차). 주소 값은 파일에 기록하지 않음
- 스케줄러 `SeongbukWeather_0900` 수동 실행 테스트: 결과 코드 0, weather.txt 기록 추가, 슬랙 전송 실패 기록 없음 (슬랙 도착은 사용자 확인). 다음 자동 실행 2026-12-20 09:00
- 포트폴리오 웹페이지 제작: `portfolio/index.html` (단일 파일, 외부 의존 없음, 반응형·다크모드 대응). 이름/직업은 CLAUDE.md, 자기소개는 작업 내용 기반 초안, 경력 3개는 예시, 연락처는 빈칸용 주소. 데스크톱(1280px)·모바일(390px) 렌더링 확인, 기본 브라우저로 열기. 수정 필요: 자기소개·경력·연락처(파일 내 ✏️ 주석 위치)
- 12/20 09:00 슬랙 미수신 원인 조사: 노트북이 절전 상태였다가 12:20:14에 깨어나며 밀린 작업이 실행됨(로그인 상태일 때만 실행되는 설정, 놓친 실행은 켜질 때 수행). 12:30 수동 업데이트 실행 → 결과 0, 슬랙 실패 기록 없음. 일일 일정(09:00)은 변경 없음
- 매일 IT 뉴스 3개 정리 완성(슬랙 제외): `4.자동화 스크립트\it_news.ps1` — ZDNet Korea·전자신문 RSS 약 60건 → 이 PC의 Claude Code(`claude -p`, 도구 차단)가 중요도 상위 3개 선정·3줄 요약, 링크는 스크립트가 원본 RSS 값 사용 → `it_news.txt` 이어쓰기. AI 실패 시 최신 3개 발췌로 대체. 작업 스케줄러 `ITNews_1200`(매일 12:00) 등록, 스케줄러 테스트 성공(결과 0). 슬랙은 환경변수 `SLACK_NEWS_WEBHOOK_URL`(새 봇)이 저장되면 자동 전송 — 아직 미저장
- 버그 수정: Start-Job 안에서 한글 질문이 깨져 AI 선정이 실패 → 프롬프트를 UTF-8 파일로 전달하는 방식으로 변경(백업 `_old_bak\it_news.ps1.pre-fix1.bak`). `it_news.txt`에 테스트 기록 3건(대체 방식 1, AI 2) 남아 있음
- IT 뉴스 슬랙 연결: 새 봇 웹훅을 사용자 환경변수 `SLACK_NEWS_WEBHOOK_URL`에 저장(날씨용과 다른 주소 확인), 테스트 실행 → "슬랙 전송 완료" 응답. 🚨 웹훅 주소가 대화창에 노출됨 → 재발급 권장. 주소 값은 파일에 기록하지 않음. 다음 자동 실행 2026-12-21 12:00
- IT 뉴스 모양 개선: `it_news.ps1`에 `-Style A|B|Both` 추가(백업 `_old_bak\it_news.ps1.pre-style.bak`). A=카드형(무슨 일/핵심/영향+태그), B=한눈에 보기+상세+시사점(AI 해석 표시). AI가 headline/tag/what/key/impact/insight를 JSON으로 반환, 링크는 스크립트가 부착. `-Style Both` 테스트 → 슬랙 2건 전송 완료 응답. 기본값은 A(사용자가 선택하면 확정)
- GitHub CLI(gh) 2.108.0 설치 (winget, 사용자 범위). 아직 로그인(gh auth login) 안 함 — 사용자가 직접 진행 필요. 용도: Tableau Public 주간 TOP 3 웹페이지를 GitHub Pages로 공개하는 방안 검토 중
- gh 로그인 완료(웹 승인, 토큰은 윈도우 자격 증명 저장소에 보관, 범위 repo/read:org/gist, 만료되는 토큰이지만 gh가 자동 갱신). git 사용자 이름/이메일은 아직 미설정
