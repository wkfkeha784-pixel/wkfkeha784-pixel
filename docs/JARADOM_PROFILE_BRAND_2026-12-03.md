# jaradom 프로필 브랜드 적용 — 2026-12-03

## 변경 범위
- 확정된 기하학적 물고기 로고 v1.0의 SVG 원본을 `assets/jaradom-logo.svg`에 보관한다. 색상 #38BDF8 / #0F172A / #F8FAFC, 기존 도형과 비율 유지.
- README 상단에 실명과 소문자 브랜드 jaradom, 공개 기술 블로그 링크 추가. 기존 프로젝트 링크, 역할, 성과 수치, 기술 경험, 공개 연락처 유지.
- 교육 과정 종료에 맞춰 예정 표기를 제거하고 Labbit DR 사전검토 표현을 과거형으로 정리. 실제 DR 시험 완료나 추가 자격 취득을 주장하지 않는다.
- Username, 계정 표시 이름·아바타, Bio·Website·Pinned, 블로그·포트폴리오 소스 및 공개 범위는 변경하지 않는다.

## 적용 및 검증 상태
- 기준 main: `8928888f56d50dae058a158f854462b3fd317e3f`.
- 공개 프로필 저장소와 공개 Pages 블로그 저장소의 메타데이터 및 README를 확인했다. 별도 비공개 저장소는 공개 링크로 추가하지 않는다.
- 변경은 별도 브랜치의 PR에서 검토한다. 병합 및 실제 GitHub 프로필 화면(모바일 포함) 확인 전에는 운영 적용 완료로 표시하지 않는다.
- 계정 설정은 사용자 UI에서 직접 진행: Name 후보 Jaradom, 아바타는 승인 PNG. 기존 Bio, Website, 고정 저장소는 유지.
- Username 변경은 GitHub Pages 주소 및 자동화·기존 링크 영향도 감사 후 별도 승인한다.

## 2026-12-03 후속 적용
- 사용자 보고: GitHub Name `Jaradom` 및 승인된 프로필 이미지 변경 완료. 저장 후 실제 프로필 전체 화면은 아직 독립적으로 확인하지 않았다.
- [PR #6](https://github.com/wkfkeha784-pixel/wkfkeha784-pixel/pull/6) 변경 파일 4개와 diff 검토, 예상 head SHA 일치 조건으로 squash 병합. 병합 커밋 `850bcdb25265dc680e66f96b1e39eb49aaafbe96`.
- main의 README 및 로고 SVG 재조회로 반영 확인. PR head의 상태 검사와 Actions 실행 목록은 비어 있어 CI PASS로 표시하지 않는다.
- 다음: 실제 GitHub 프로필 표시 확인, 기술 블로그 브랜드 적용. 기존 블로그 URL·게시글·검색·분류·테마 유지. Username 변경은 계속 보류.

## 사용자 화면 및 블로그 후속
- 사용자 제공 GitHub 다크모드 화면에서 원형 물고기 아바타, 표시 이름 Jaradom, README 제목·로고와 기존 소개 및 링크 표시 확인. 캡처 범위의 시각 검토 PASS. 로그아웃·모바일 전체 화면 및 링크 클릭은 별도 미검증.
- 블로그 [PR #15](https://github.com/wkfkeha784-pixel/wkfkeha784-pixel.github.io/pull/15): PR CI [47105482280](https://github.com/wkfkeha784-pixel/wkfkeha784-pixel.github.io/actions/runs/47105482280) 성공(격리 브라우저 검사 포함), squash 병합 `e84787bd5caf801305ef9eae0c9bf5e5a1c501b4`. main에서 사이트 제목 jaradom 및 기존 baseURL 확인. 운영 배포 [47106378604](https://github.com/wkfkeha784-pixel/wkfkeha784-pixel.github.io/actions/runs/47106378604)는 최초 조회 당시 진행 중. 실제 공개 화면 검증 전 완료로 표시하지 않는다.

## 포트폴리오 리디자인 — 승인된 방향, 구현 보류 (2026-12-03)
- 사용자 승인: 기술 블로그의 미니멀 디자인을 공통 기준으로 하되, 취업용 포트폴리오는 실명 중심, jaradom 로고는 보조 요소로 사용한다. 동시 작업 중이므로 포트폴리오 저장소·Vercel·제출 파일은 변경하지 않는다.
- 읽기 전용 검토 기준: [portfolio main 6e88db7](https://github.com/wkfkeha784-pixel/cloud-infra-portfolio/tree/6e88db77dcf3fa02e4ad72d66c56896feb62db3c). 재개 시 최신 main과 다른 작업의 변경 사항을 다시 확인한다.
- 대형 Hero·추천 프로젝트 중복·장식 카드·그라데이션·불필요한 영문 표제를 줄인다. 간결한 소개, 일관된 프로젝트 목록, 경력·학력·자격·연락처, 공통 상세 문서 레이아웃. 블로그와 유사한 타이포그래피·여백·라이트/다크모드, 공식 심볼·파비콘·공유 이미지 적용.
- React/TypeScript/Vite, Vercel, 기존 URL/앵커, 실제 아키텍처·성과 수치·스크린샷·공개 링크·접근성 테스트 유지. UI 간소화와 기술 콘텐츠 축소를 혼동하지 않는다. [협업 중심 작성 정책](https://github.com/wkfkeha784-pixel/cloud-infra-portfolio/blob/main/docs/PORTFOLIO_STORY_POLICY_20261023.md) 준수. 교육 종료 표기 등 사실 갱신은 재개 시 최신 근거와 대조한다.
- 기존 PDF/PPTX와 과거 제출본은 수정하지 않는다. 재개 시 별도 브랜치/Preview에서 홈 → 공통 상세 레이아웃 → 네 프로젝트 → 콘텐츠·링크·320/390/768/PC 및 키보드·테마 검증 → CI → 승인 후 병합·배포·운영 검증.
- 상태: DEFERRED. 사용자 재개 요청 전 구현하지 않는다. 이 기록은 포트폴리오 외부의 프로필 관리 문서에만 저장한다.
- 블로그 main 배포 Actions [47106378604](https://github.com/wkfkeha784-pixel/wkfkeha784-pixel.github.io/actions/runs/47106378604) completed/success 재확인. 실제 운영 브라우저 확인은 별도.

## Username 전환 사전 감사 — HOLD (2026-12-03)
- 후보 jaradom784의 등록 가능 여부는 계정 설정에서 최종 확인해야 한다. 현재 Username은 변경하지 않는다.
- 연결 계정 소유 저장소 7개 목록 재조회. 기존 프로필 저장소 이름과 Pages 저장소 이름, Hugo baseURL, 공개 포트폴리오 및 프로필 링크가 현재 Username에 의존한다.
- 전환 시 프로필 저장소를 새 Username과 일치시키고 Pages 저장소명 및 baseURL을 정합화해야 한다. 기존 github.io 주소의 지속적인 리디렉션을 전제하지 않는다. 기존 프로젝트 slug는 유지한다.
- [GitHub Username 변경 영향](https://docs.github.com/en/account-and-profile/concepts/username-changes), [참조](https://docs.github.com/en/account-and-profile/reference/username-reference), [프로필 README](https://docs.github.com/en/account-and-profile/how-tos/profile-customization/managing-your-profile-readme), [Pages](https://docs.github.com/en/pages/quickstart) 확인. 이전 프로필 링크·mentions·gists 및 서명/커밋 귀속 영향, CODEOWNERS, 원격 URL을 검토한다.
- 전환 전 로컬 clone/자동화·연결 앱/Vercel Git 연동·공개 링크를 점검하고 기존 작업과 조율한다. 원격 코드 검색이 빈 결과였으므로 전체 참조가 없다고 판단하지 않는다. 자동화 정의 재조회는 도구 오류로 미완료. 실제 블로그 URL의 외부 접속도 이 도구에서 확인되지 않았다.
- 포트폴리오 동시 작업 중인 상태에서 Username까지 변경하면 계정 전역의 의존성에 영향을 줄 수 있으므로 실제 변경은 조율 후 별도 승인한다. 현 단계에서 저장소/URL/연결 설정은 변경하지 않는다.

## 블로그 시각 확인 및 소개·공유 개선 (2026-12-03)
- 사용자 제공 운영 화면(데스크톱 다크모드)에서 jaradom 로고/이름, 기존 계층 카테고리 및 복합 필터, 글 목록(9개 표시)을 확인하고 시각 PASS. 실제 검색 조작·라이트모드·모바일은 이 화면만으로 재검증하지 않는다.
- [PR #16](https://github.com/wkfkeha784-pixel/wkfkeha784-pixel.github.io/pull/16) 생성. 기준 main e84787bd5caf801305ef9eae0c9bf5e5a1c501b4, head fc5a8a2f7bc5b3aa7aecaac369b16b6bbf99f87a. 소개 페이지, footer GitHub 링크, OG/Twitter Card, 공통 1200×630 PNG 및 검증 코드만 변경. 게시글·기존 URL·검색·테마 및 포트폴리오 저장소 변경 없음.
- OG 원본 PNG는 기존 Google Drive 브랜드 폴더에 저장(https://drive.google.com/file/d/1RA5GOcjv6Pnv0Jz5XIqMq0ldrzzKH3aR/view). 웹용 4색 PNG는 기존 브랜드 컬러와 동일한 구성을 유지하며 3451 bytes, SHA-256 cf0f9c5342c111f5f85aec56d5ac3cd21c90f696711868ac212897d3c4392af0. CI에서 무결성 및 크기 검증하도록 설정.
- [PR CI 47110905515](https://github.com/wkfkeha784-pixel/wkfkeha784-pixel.github.io/actions/runs/47110905515) 진행 중. 병합·배포·공유 서비스 실제 미리보기 확인은 미완료. 포트폴리오 동시 작업 및 Username 변경은 계속 보류.

## 소개·공유 기능 PR 병합 후속
- PR #16 CI 47110905515 completed/success, build의 격리 브라우저 및 실제 발행용 빌드 단계 성공 확인. PR deploy는 설계대로 skipped.
- 예상 head fc5a8a2f7bc5b3aa7aecaac369b16b6bbf99f87a 조건으로 squash 병합: 34f436dd7f30a5193db4f0b001fc3e4676e8c75d. main의 소개 문서, 메타데이터 템플릿 및 OG PNG blob 재조회 완료.
- 운영 배포 [47111533988](https://github.com/wkfkeha784-pixel/wkfkeha784-pixel.github.io/actions/runs/47111533988)는 최초 조회 시 in_progress. 실제 공개 페이지 및 공유 플랫폼 렌더 확인은 별도.
- 포트폴리오 동시 작업과 Username 전환은 사용자 결정대로 보류. 기존 브랜드 자산 및 콘텐츠 유지.

## 포트폴리오 개편 재개 (2026-12-03)
- 사용자 승인으로 포트폴리오 구현 보류 해제. 블로그 PR #16 main 배포 47111533988의 build/deploy completed success 확인. 운영 소개/공유 미리보기 별도 미검증.
- 포트폴리오 최신 main c81ff14273c44e317ec091987959214302562202 및 작성 정책 재조회. 기존 Labbit Draft PR #38은 보존한다.
- [디자인 PR #43](https://github.com/wkfkeha784-pixel/cloud-infra-portfolio/pull/43), head 261d46e13b3dc4875d519243c1f69af17384a4ec, 8개 변경 파일. PR #38과 경로 중복 0개 확인. 기존 main 변경 없음.
- 1차: 홈 문서형 목록, 공통 헤더/푸터, SVG 로고/파비콘, 블로그 링크. 프로젝트 데이터·상세 내용·기존 테스트 유지, 신규 4개 화면 폭 테스트. 중복 추천 설명 대신 짧은 바로가기만 유지. 기존 ICO 및 OG는 보존.
- Web CI 47112307648 / Browser QA 47112307645 최초 조회 시 진행 중. 병합·Preview 실제 화면·운영 배포 미완료. 후속: 상세 공통화, 전체 다크모드, OG, 회귀·콘텐츠 검증. Username 변경은 별도 의존성 감사·승인 전 보류.

## 포트폴리오 상세·증빙 디자인 증분
- 사용자 강조: 증빙 스크린샷을 충분히 크게 표시하되 화질 저하/과도한 확대를 피한다. 원본 종횡비, 직접 파일 열기, 실제 해상도와 출처 보존을 우선한다.
- PR #43 1차 head 261d46e13b3dc4875d519243c1f69af17384a4ec의 Web CI 47112307648, Browser QA 47112307645 completed/success 및 Vercel commit status success 확인. 실제 Preview 시각 검증은 별도.
- 2차 head 114bc4f3d0e9a0a685fb7e1e86941c09b630f2d3: 네 프로젝트 상세 공통 읽기 CSS, 증빙 크기·비율·직접 파일 링크, 해상도별 테스트 추가. 전체 13개 변경 파일 및 Draft #38과 변경 경로 중복 0개 재조회. 기존 main/운영 미변경.
- 실제 시연 WebP 5개 가로 1490–1653px 확인. Bluebell 교체 인스턴스 복구 SVG 내부 WebP는 240×114px, 원본 폭으로 제한하고 더 좋은 공개 원본 확보 시 교체. 현재 이미지 바이트 재압축·업스케일하지 않음.
- Web CI [47113645437](https://github.com/wkfkeha784-pixel/cloud-infra-portfolio/actions/runs/47113645437) 및 Browser QA [47113645405](https://github.com/wkfkeha784-pixel/cloud-infra-portfolio/actions/runs/47113645405) 최초 조회 in_progress. 최종 Preview 이미지·다크모드·OG·병합·운영 검증 미완료. Username 보류 유지.

## 포트폴리오 테마·실제 캡처 및 증빙 원본 조사
- 사용자 승인: Google Drive 및 기존 영상 원본 자료를 필요 범위에서 조사해 증빙 품질을 높인다. 공개 가능성·사실 귀속 검증 없이 비공개 원본을 커밋하지 않는다.
- PR #43 2차 head 114bc4f3d0e9a0a685fb7e1e86941c09b630f2d3의 Web CI 47113645437 및 Browser QA 47113645405 success. artifact 15724990019를 실제 다운로드·열어 홈/상세 PC, 모바일 및 증빙 대표 캡처 비교. 이미지의 넓은 표시와 캡션·직접 파일 링크 확인. 240×114 복구 사진은 작은 원본 그대로 표시되어 가독성 개선 후보 유지. 캡처에 보이는 키보드 focus outline은 검사 상태로 구분한다.
- Drive 수료 백업 Bluebell 폴더에 시연 MP4 및 최종 발표 자료를 확인. Library의 Portfolio_Evidence_2026 원본화질 ZIP·개선캡처 ZIP 실제 열람, manifest 및 해상도 조사. 1920×1080 원본 프레임과 BB01/02/03/06 크롭 존재. 이전 G43-2 감사에 따르면 영상과 현재 복구 시험 인스턴스가 다르며, ZIP은 비공개·비식별 검토 필요. 동일 시험 증빙의 고화질 원본이라고 단정할 수 없어 교체 보류. Drive/팀 원본 변경·공개 없음.
- 3차 head beab2cae2a1690819d1daba52fae1df845f3aae5: 기존 라이트 색상값을 fallback으로 유지하면서 다크 테마 색상 토큰, 초기 시스템 설정/사용자 전환/저장, 전체 5개 경로 3개 화면 폭 테마 검사 추가. 이미지 픽셀·프로젝트 콘텐츠·기존 경로 미변경. PR #38과 변경 경로 중복 0개 재확인.
- Web CI 47114774190 success, Browser QA 47114774319 in_progress, Vercel pending(최초/최종 관측 시점 기준). 다크 실제 화면/공유 이미지/최종 콘텐츠 감사/병합·운영 배포 미완료. 기존 main 및 제출본 유지. Username 보류.

## 프로젝트 소개 개선 및 테마 시각 검토
- 사용자 요청: Bluebell이 무엇을 하는 서비스인지 명확히 설명하고 전체 완성도를 계속 검토한다. Drive 최종 발표 PDF 2–4, 9쪽과 기존 시연 캡션을 대조해 방명록 서비스 기반 AWS Web/WAS–온프레미스 MariaDB 구축 및 장애 복구·관측 검증을 명시한다. 통제 시험 조건·개인/팀 기여·성과·기존 증빙은 보존한다.
- PR #43 3차 head beab2cae2a1690819d1daba52fae1df845f3aae5 Web CI 47114774190 / Browser QA 47114774319 completed success 확인. Artifact 15725300990(32,048,221 bytes) 다운로드 및 1440px/390px 홈+4개 상세 첫 화면 실제 캡처 비교. 다크 배경, 제목·링크·주요 결과·모바일 헤더 시각 확인. 캡처의 h1 포커스 테두리는 자동화 경로 상태이며 장식으로 오인하지 않는다. 전체 스크롤 구간의 다크 시각 검증은 별도.
- 4차 head 0b6c40369ebaf4ddc834222369a8e7c417f10bbe: Bluebell 제목/요약 변경, 네 프로젝트의 서비스 소개와 실제 결과 분리, 테스트 추가. PR #38의 projects.ts와 portfolio.spec.mjs 등 변경 경로를 피하기 위해 표현 계층 projectPresentation.ts 사용. PR #38과 전체 26개 변경 경로의 중복 0개 확인. 추후 #38 종료 후 중복 제목 정합화 필요.
- 최신 Browser QA 47115810081 최초 관측 queued, Web CI 및 Vercel 최종 상태 미확인. 최신 소개 변경과 전체 다크 증빙/공유 이미지/콘텐츠 감사·운영 배포는 미완료. 기존 main 및 Drive 원본은 변경하지 않음. Username 보류.

## 회귀 실패 수정 및 전체 다크모드 검증 확대
- 4차 HEAD 0b6c40369ebaf4ddc834222369a8e7c417f10bbe의 Web CI 47115810139 success, Vercel success, Browser QA 47115810081 failure(102 passed/2 failed). Job 144286370164 로그로 PC·모바일 홈의 기존 Bluebell 3-Tier 기술 설명 누락이 원인임을 확인했다.
- PR #43에 서비스 설명과 원래 기술 구성 문구를 함께 표시하고, 기존 테스트를 보존한 채 신규 검사를 강화했다. 76b4c703 이후 대비 검사 정규식 오류를 재조회에서 발견하여 de4fc9c2de04545fbd59086c74eea793c5b99728에서 수정. 전체 다크 페이지 이미지 로딩·PC/390px 전체 캡처·일반 텍스트 대비 진단 JSON 추가(진단은 WCAG 전수 인증 아님). 이전 관측에서 PR #38 변경 경로와 중복 0개. main은 c81ff14273c44e317ec091987959214302562202 유지.
- 포트폴리오 공유 이미지 원본 PNG 1200×630(실명/직무/공식 로고)를 제작·검토하여 [기존 Drive 브랜드 폴더](https://drive.google.com/file/d/1p_wBfl15aigxXinpTvNQTCfB9CPpC8xZ/view)에 저장했다. 원본 SHA-256 97fe6313700f8e08f77c7f61047c22686bdf34f9906de038e9e171b890435585. GitHub 이미지 바이너리 전송 확인 실패로 OG 메타데이터·기존 공개 이미지 미변경. 원본 그대로 전송해 재검증할 것.
- 최신 CI 관측: [{"id":47118638173,"name":"Web Portfolio CI","status":"in_progress","conclusion":null},{"id":47118638142,"name":"Portfolio Browser QA","status":"in_progress","conclusion":null}]. 최종 전체 다크 캡처·대비 후보·콘텐츠 통합·OG 적용·운영 병합/배포 검증 미완료. 기존 #38, Drive 원본, Username은 변경하지 않았다.

## 전체 다크모드 감사 및 OG 웹 적용
- PR #43 HEAD de4fc9c2de04545fbd59086c74eea793c5b99728: Web CI 47118638173 / Browser QA 47118638142 completed success. 회귀 오류 해결 확인. Artifact 15725484198 (49,700,915 bytes) 실제 다운로드·열람, 5경로 × 3폭 대비 진단 총 1,524건(반복 포함), skipped 0 / 미달 0. PC/390px 전체 캡처 10개 비교에서 심각한 배치/잘림 없음. WCAG 전체 인증이나 실제 운영 접속 검증은 아님. 240×114px Bluebell 증빙은 동일 시험 고해상도 원본 미확인으로 보존.
- 신규 HEAD f16d2a880a359b66bad1257258d3655e0d132982에 포트폴리오 OG 웹용 4색 PNG 적용. 1200×630 / 4,983 bytes / SHA-256 5edcdc10606ba5700d643b66edd934d4c1a7128a2bd07bf32279216853adef5c / Git blob b6b08f3c8583136adcef8e2b57cedab2dc7e5024. 로컬 디코딩/시각 검토 및 Git blob 재조회 일치. OG/Twitter 공통 버전 URL /social/jaradom-portfolio-v1.png, 기존 PNG와 Drive 원본 보존. HTTP MIME/크기/해시/5경로 메타 테스트 추가.
- 최신 Web CI 47120437849, Browser QA 47120437731 최초 확인 in_progress. 변경 경로 28개, #38 중복 0개, main c81ff14273c44e317ec091987959214302562202 보존. 큰 CSS 통합은 현재 검사 기준을 유지하기 위해 보류. 최신 검사 및 실제 Preview 최종 검토, 승인 후 병합/운영 검증 남음. Username 변경 및 저해상도 증빙 원본 교체는 별도 보류.

## 운영 반영 직전 최종 보존 감사 — 2026-12-03
- PR #43 HEAD f16d2a880a359b66bad1257258d3655e0d132982, main c81ff14273c44e317ec091987959214302562202. 두 Git tree를 전체 비교(둘 다 truncated=false): 변경 28개, 삭제 0개, 기존 public/evidence·images·diagrams·assets 하위 증빙 자산 8개 모두 동일 blob SHA. public 변경은 공식 favicon.svg 및 신규 OG PNG뿐이다. projects.ts, App.tsx, Durian/OneReport/Labbit 상세, package.json, vercel.json 및 두 CI workflow도 동일 SHA. package-lock.json은 양쪽 기준에 존재하지 않음. #38과 변경 경로 중복 0개. Bluebell 상세 diff는 증빙 공통 컴포넌트 및 소개 문구 변경뿐이며 기존 본문·시험 조건 유지. 공통 30초 소개는 서비스 목적 및 기존 결과로 변경.
- 최신 Web CI 47120437849 success, Vercel GitHub commit status success 및 PR bot의 Ready/Preview 링크 확인: https://cloud-infra-portfolio-git-design-jaradom-8656cb-wkfkeha784-7177.vercel.app . Vercel 연결 상세 조회는 404/403으로 제한되어 실제 Preview 렌더링 독립 검증은 미완료. 접근 보호/공유 설정은 변경하지 않음.
- Browser QA 47120437731은 최신 조회 시 in_progress. 현재 디자인 범위 동결, PR #43 main 병합 및 운영 변경 없음. 다음 게이트: 해당 HEAD의 Browser QA success 및 Preview 사용자 확인, 병합 승인 확인 후 운영 배포/실제 화면 검증. #38 및 Username 변경 보류. 저해상도 증빙 교체 및 대규모 CSS 통합은 별도 후속 작업으로 유지.

## 사용자 Preview 피드백 — 팀 프로젝트 기술 사례집 및 증빙 선택 영역
- 사용자 확인 화면: 브랜드/다크모드 기반 유지, 증빙 패널 경계 잘림 및 어색한 다음 검증 과제 제거 요청. 추가 승인: 개인 담당뿐 아니라 팀 발표자료 웹버전처럼 전체 서비스 기능, 아키텍처, 구현 방식 설명 확대.
- PR #43 이전 f16d2a880a359b66bad1257258d3655e0d132982의 Web CI 47120437849 / Browser QA 47120437731 completed success. 신규 head 789c68965a9224efd2c810fea9bb5f547bb58593: 공통 ProjectImplementation으로 4개 프로젝트의 팀 기능/구현 흐름을 추가하고 Durian의 서비스/배포 아키텍처를 보강. Drive durian.pdf 18쪽 실제 열람(서비스/배포/Waiting Room/CAPTCHA/Terraform/회고). 다른 3개는 현재 공개 소스 및 기존 확인 근거 기반 초안; 각 최종 발표자료 전체 대조 추가 필요. 개인/팀 귀속 및 실제 검증 범위 유지.
- 공개 WebP 5개 시각 확인. 4개 신규 SVG 선택 영역으로 Durian Kafka 패널 1032×378, 입장/지표 1528×655, Bluebell CPU/메모리 1455×299, 메시지 관리 714×280. 각각 GitHub에서 재조회하여 내장 WebP 바이트가 기존 공개 파일과 일치함을 확인. 원본 링크 유지, 합성/업스케일 없음. 기존 저해상도 복구 사진 및 Target Group 요약 유지. 원본 영상 ZIP 조사에서 영상 자체의 일부 잘림 및 비공개/민감정보 확인; 비공개 원본은 공개하지 않음. 전체 시계열 직접 증빙과 시연 화면의 귀속 구분.
- Durian/Bluebell 후속 과제 독립 블록 제거 및 회고 마무리, 중요한 시험 제한은 해당 결과 옆에 보존. 기존 탐색 문구 유지. 37개 변경 경로, Labbit #38 중복 0개, main c81ff14273c44e317ec091987959214302562202 유지. 최신 Web CI 47126084482 in_progress, Browser QA 47126084478 pending(관측 시점). 새 패널 실제 렌더, 나머지 발표자료 대조 및 최종 디자인 승인 전 운영 병합하지 않음. Username 보류.

## Bluebell 발표자료 기반 사례집 확장
- 웹은 첫 화면에 개인 역할·성과를 간결하게, 상세에서 팀 전체 설계·기능·구현·검증을 설명하는 구조로 유지. 제출용 PDF/PPT 원본은 변경하지 않는다.
- Bluebell_final_presentation.pdf 22쪽 열람 완료. 네트워크 경계·2AZ·NLB·Bastion/NAT, Ansible/Swarm 배포, DB 3노드/Proxy/Cron/S3 Lifecycle, Exporter 및 Alerting, 팀 역할 분담 5개(팀원 실명 제외)를 보강했다. 발표자료 p14의 복제 모드 표현 상충 및 p12/19 Enabled 감지 설명과 최종 통제 시험의 차이는 기록하고 과장하지 않는다. 기존 시험 조건과 성과 유지.
- PR #43 HEAD aa5f9ce9046137de2a3d00b1977d60bed1c2903e, 변경 37개, PR #38 경로 중복 0개, 기존 main c81ff14273c44e317ec091987959214302562202 유지. 이전 789c6896 Web CI 47126084482 success / Browser QA 47126084478 in_progress. 신규 Web CI 47127035793 in_progress / Browser QA 47127035755 pending. 신규 실제 화면·이미지 최종 검증 및 OneReport/Labbit 발표 원본 대조 남음. 운영 미반영.

## OneReport 원본 대조 및 재개 체크리스트
- Drive OneReport 사업 제안서 PDF 14쪽 전체 및 실행방법 MD 열람. 실제 AWS PoC와 KT G-Cloud/Managed KS/AI Foundry/고가용성/Blue-Green 제안 구분, 팀 8인 역할 분담(실명 비공개), 기존 개인 Backend 기여·PR 검사·Smoke 기록 유지. 예상 사업 효과 그래프를 실측 성과로 사용하지 않음. 공개 범위 보호.
- PR #43 HEAD fd49e7cb20efe273a628aedefcba7f1fae7be574, 중간 157dacac514931ae8ffb330f9efb5edb1063f6ab 이후 제안과 실제 구현의 CSS/테스트 선택자를 분리. 변경 파일 39개, #38 중복 0개, main c81ff14273c44e317ec091987959214302562202. 최신 CI 관측 [{"id":47128279132,"name":"Web Portfolio CI","status":"in_progress","conclusion":null},{"id":47128279378,"name":"Portfolio Browser QA","status":"in_progress","conclusion":null}]. 이전 789c6896 Browser QA cancelled, aa5f9ce9 Web CI success/Browser QA 진행 중(직전 관측); 취소를 성공으로 처리하지 않는다.
- [재개용 릴리스 체크리스트](https://github.com/wkfkeha784-pixel/cloud-infra-portfolio/blob/design/jaradom-minimal-home-v1/docs/JARADOM_RELEASE_CHECKLIST.md) 신규 작성 및 HEAD 재조회. 기존 상세 이력 docs/JARADOM_MINIMAL_REDESIGN_2026-12-03.md와 함께 사용. 게이트 A~F: 레이아웃/테마, 발표 원본, 증빙, 콘텐츠 감사, 최신 CI/시각, Preview/승인/운영. 다음은 Labbit 발표 본편 원본 대조(Drive 파일 ID 1OXbBF1a8WSaLXR1ZSssP_pX_gOkCAy3s), 시연 증빙 및 #38 보호, 이후 실제 이미지 크롭 QA 및 네 프로젝트 전체 검토. 원본·main·제출본·Username 변경 없음. 운영 병합 전 별도 승인 유지.

## Labbit 최종 발표 원본 대조 및 4개 프로젝트 사례집 초안 완료
- Drive Labbit_발표자료.pdf(파일 ID 1OXbBF1a8WSaLXR1ZSssP_pX_gOkCAy3s) 실제 32쪽 전체 열람. 이 PDF에 OneReport 부록 없음. p2–9 서비스/7인 역할, p10–13 인프라·FinOps·WAF, p14–19 수명주기·Valkey Owner/peer/PostgreSQL·Connector 보안, p20–23 CI/GitOps·운영망·배포 문제, p24–27 관측, p28–30 DR 설계 및 안전 제어를 공통 컴포넌트에 보강. 팀원 실명·비공개 원본 이미지 미게시. 공식 통합 RTO/RPO 미측정·미검증 유지. 발표자료의 절대적 보안/무중단 주장 및 팀 성능 수치는 별도 시험 증빙 확인 전 새 성과로 추가하지 않음.
- PR #43 HEAD 6b0f641f5befc0573ddaef808c64790582224b2d, 중간 45b684f3 이후 Durian 캡션 금지 명칭 회귀 수정 및 관측 흐름 분리. 이전 fd49e7cb Browser QA 47128279378 failure(108 pass/4 fail), Job 144330727715의 QueuePilot 캡션 회귀가 네 폭 모두의 원인. 기존 테스트 유지, 최신 재검증 필요. 현재 변경 39개, #38과 중복 0개, base c81ff14273c44e317ec091987959214302562202, CI [{"id":47129894187,"name":"Portfolio Browser QA","status":"in_progress","conclusion":null},{"id":47129894092,"name":"Web Portfolio CI","status":"in_progress","conclusion":null}]. 기준 main 및 운영 미변경.
- [릴리스 체크리스트](https://github.com/wkfkeha784-pixel/cloud-infra-portfolio/blob/design/jaradom-minimal-home-v1/docs/JARADOM_RELEASE_CHECKLIST.md) 갱신 및 재조회: B 원본 대조 4/4 완료, 다음 C 증빙 실제 패널 검사, D 콘텐츠 정합성/정보 계층, E 최신 CI·양 테마 PC/모바일 전체 화면, F 사용자 Preview 및 명시적 승인 후 병합/운영 검증. Labbit 영상/작업일지 추가 원본 선별은 미실시. #38 및 Username 별도 보류.

## 기술 설명의 시각적 전달력 강화 및 실제 증빙 감사
- PR #43 HEAD 9a5a463acb3b9a6945be2a6307c74abc1a725e76: 9e5b06af 주제별 구조·신규 ProjectVisual 관계도 6개, 이후 9a5a463a 관측 방향 명료화 및 양 테마·4폭 responsive 검사/개별 그림/라이트 전체 캡처 추가. 네 프로젝트 전체에 기능별 설명과 그림 연결, Labbit 5개 주제, 역할 2열/모바일 1열, 순서도 화살표. HTML 기반 테마 대응, 새 라이브러리 없음, 실제 증빙과 개념도 구분. #38 변경 파일과 중복 0개, main c81ff14273c44e317ec091987959214302562202 유지.
- 직전 6b0f641f Web CI 47129894092 / Browser QA 47129894187 success. artifact 15735058708 63,486,948 bytes 실제 다운로드, PC figure 6장 시각 검토: 4개 선택 패널 주요 요소 온전함, Target Group 유지, 240×114 교체 노드 원본 한계 보류. 기존 다크 대비 진단 15개 JSON/1956건(반복 포함)/skipped 0/4.5 미달 0. 신규 관계도 QA는 아직 완료 아님. 최신 관측 [{"id":47131578120,"name":"Portfolio Browser QA","status":"pending","conclusion":null},{"id":47131578026,"name":"Web Portfolio CI","status":"in_progress","conclusion":null}]. 변경 41개.
- [릴리스 체크리스트](https://github.com/wkfkeha784-pixel/cloud-infra-portfolio/blob/design/jaradom-minimal-home-v1/docs/JARADOM_RELEASE_CHECKLIST.md) 및 상세 이력 갱신. 다음: 최신 CI 로그 및 actual figure/light-dark full-page 캡처 검사, 모바일 가독성, 전체 콘텐츠 정확성 감사, 필요 시 동일 시험의 공개 가능한 증빙 선별, Preview 승인 이후 운영 검증. 병합·배포·Username 변경 없음.

## 모바일 증빙 확대 및 기술 주제 탐색 개선
- 이전 성공 artifact 15735058708의 390px figure 6장 추가 실제 확인: 패널 경계와 이미지 비율 유지, 넓은 대시보드의 축소 글자 가독성 개선 필요. PR #43 HEAD 08b544d003b28a882f889ece90cc47f43e80fe6d에서 선택 영역 SVG 4개에 크게 보기 링크 추가(기존 원본 링크 보존, 픽셀 변경 없음), 팀 구현 12개 주제에 안정적인 id·바로가기·기존 키보드 focus/해시 이동 재사용. 확대 링크 및 주제 탐색·새로고침 회귀 검사 추가. 기존 240×114 저해상도 증빙 교체 보류.
- 변경 42개, #38 중복 0개, main c81ff14273c44e317ec091987959214302562202 유지. 최신 CI 관측 [{"id":47133097376,"name":"Web Portfolio CI","status":"in_progress","conclusion":null},{"id":47133097365,"name":"Portfolio Browser QA","status":"in_progress","conclusion":null}], 직전 9a5a463a CI [{"id":47131578026,"status":"completed","conclusion":"success"},{"id":47131578120,"status":"completed","conclusion":"success"}]. 소스 재조회로 링크 및 12개 주제 ID 확인. 상세 이력·릴리스 체크리스트 갱신. 다음에는 새 기능 추가를 중단하고 최신 CI/실제 신규 관계도 24개 캡처 및 라이트·다크 전체 화면, 콘텐츠 정합성 검토에 집중. 운영 병합/배포 미실시, 승인 게이트 유지.

- 추가 실제 관계도 감사: 이전 HEAD 9a5a463acb3b9a6945be2a6307c74abc1a725e76의 Web CI 47131578026/Browser QA 47131578120 모두 success. Artifact 15739665112(76,179,729 bytes) 실제 다운로드 및 6개 관계도 × 1440/390 × light/dark = 24장 확인. PC는 972px figure로 양 테마 배치와 내용 양호. 390px은 세로 방향 정상이나 Bluebell 및 Labbit Owner/관측 개별 캡처에서 고정 헤더·skip-link가 figure 위에 찍혀 일부 가림 발생. 요소 캡처 스크롤 및 실제 접근성 동작 구분 필요(실제 사용자 화면 결함으로 확정하지 않음). Labbit 관측 그림 358×1413px로 긴 모바일 스크롤 확인. 다음 작업은 최신 08b544d0 검사 결과, 실제 뷰포트의 앵커/헤더 가림 판별 및 깨끗한 캡처, 전체 본문 정합성 최종 감사. 신규 기능 확대 지양. 최신 CI 재조회 [{"id":47133097365,"name":"Portfolio Browser QA","status":"in_progress","conclusion":null},{"id":47133097376,"name":"Web Portfolio CI","status":"completed","conclusion":"success"}]. 이 추가 감사는 CI 재시작을 피하기 위해 통합 기록에만 적고 PR 체크리스트는 다음 수정 단위에 동기화한다.

## 사용자 실제 화면 피드백: 소개 중복 제거·홈 목차·정렬
- 사용자 4개 화면 검토: 상세 hero/30초 소개/overview의 중복, 홈 좌측 여백과 상세 목차의 일관성 부족, hero 링크 세로 기준 불일치. PR #43 HEAD b0b04a79c7a2981923ee6551b6515dacbc847f36: 독립 30초 소개 삭제, hero 서비스·성과 및 overview 일정/팀/개인 기여/본문 보존. Durian 중복 결론 제거. LabbitDetail.tsx는 #38 소유 경로라 건드리지 않고 ProjectQuickRead를 임시 null 호환으로 유지; #38 조율 이후 남은 import/call/미사용 CSS 정리. 홈 180px sticky 목차·6개 hash 링크, 상세와 동일한 1180px 상한, 960px 이하 단일 열, 기존 먼저 볼 프로젝트 유지. hero 링크 inline-flex/center 및 화살표 span 통일.
- 이전 08b544d0 Web CI success / Browser QA 47133097365 failure(137 pass/1 fail). OneReport 320px 동일 boundary 재클릭 후 제목 위치 predicate timeout. App 프로그램적 스크롤 instant로 바꿔 smooth/focus 경합 가능성 완화, 기존 검사 유지. 원인 확정 및 실제 통과는 최신 QA 필요. 신규 주제 앵커의 헤더 가림 검사 추가. isolated 관계도 캡처에서만 고정 헤더/skip-link 숨김, 실제 viewport/full-page 유지.
- 현재 변경 43개, #38 파일 중복 0개, main c81ff14273c44e317ec091987959214302562202 보존. 최신 CI 관측 [{"id":47135855629,"name":"Web Portfolio CI","status":"in_progress","conclusion":null},{"id":47135855340,"name":"Portfolio Browser QA","status":"in_progress","conclusion":null}]. 체크리스트·상세 이력 갱신. 다음은 최신 테스트 결과, 실제 양 테마 홈/상세 화면 및 헤더 가림 확인, 전체 콘텐츠 정합성 감사. 운영 미반영; 명시적 승인 전 병합하지 않는다.
