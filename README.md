# Butter Office · 버터 본부

비서실 대시보드 (단일 HTML). `index.html` 하나로 열립니다.

- 오피스: 아이소메트릭 오피스 + 6개 공간 핀 → 파트 상세 시트
- 회의실: 결정 대기 안건 · 회의 메모
- 작업실: 완료 작업 타임라인 (바틀로그 발행 기록 등)
- 현황: 파트별 가동 현황 · 핵심 리마인드
- 메모: 추가/수정/삭제/체크 (localStorage 자동 저장)
- 💾 백업: JSON 내려받기 · 클립보드 복사 · 백업 파일 복원
- 화면의 안건·메모·리마인드는 예시이며, 앱 안에서 직접 추가·수정·삭제할 수 있습니다

## 열기
`index.html`을 브라우저로 열면 바로 동작합니다 (이미지·스타일·스크립트 모두 내장, 인터넷 불필요).

## 나중에 웹주소(GitHub Pages)로 올릴 때
1. github.com/new 에서 공개 저장소 `butter-office` 생성 (README 불필요)
2. `git push` 로 `index.html` + `.nojekyll` 업로드
3. Settings → Pages → Deploy from a branch → `main` / `/ (root)` → Save
4. `https://<아이디>.github.io/butter-office/` 접속 확인
