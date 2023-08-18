## Git-flow 전략

`Git-flow`는 기본적으로 5가지의 브랜치를 사용하여 운영한다.

* 주요 브랜치 - `master`, `develop`
* 서브 브랜치 - `feature`, `release`, `hotfix`

1. `Projects`에서 칸반 보드 형태로 해당 주기에 맞는 `Sprint`를 생성한다.
2. `Issues`에서 이슈 생성(작업 티켓) + `Milestone`과 연동시킨다. 
3. `develop`에서 해당 브런치 이슈를 생성한다.
   * [일반] 기능 추가: `feat/{#issue number}-{function name}-task` 
      * ex) `feat/3-google-login-be`
   * [예외] 출시 버전에서 발생한 버그 수정: `hotfix/{#issue number}-{urgent name}-task`
      * ex) `hotfix/5-google-login-be`
4. 작업 완료 후(commit->push), `작업 브랜치` -> `develop`로 PR (PR은 `Projects` - 해당 `Sprint` 주기와 연동시킨다)
5. Merge 하기 전에, **코드 리뷰** 진행(협업) -> 반영 사항을 수정하여 추가 commit 후 merge
   * Merge 종류는 `squash and merge`로 한다.
6. `develop` 브랜치에서 배포하여 기능 동작을 확인한다. (FE 배포 방법, BE 배포 방법)
7. 배포 가능한 상태가 되면, `develop` -> `master` 브랜치로 PR & Merge
   * commit message는 `Create a merge commit` 작성한다.
8. `release`에 작업 내역 관련하여 release 노트를 작성한다. (`master` 브랜치 기준)
9. 상용 환경에 `master` 브랜치로 배포하여 기능 동작을 확인한다. (FE 배포 방법, BE 배포 방법)

## Commit message 컨벤션

* commit message 구조는 크게 3가지로 나눈다.

```markdown
type: subject -> 제목
(한 칸 띄우기)
body(생략 가능) -> 본문
(한 칸 띄우기)
footer(생략 가능) -> 꼬리말
```

* 우차차 팀원들은 기본적으로 아래의 컨벤션을 준수합니다.

> commit type

* commit 에서 () 안에는 패키지명을 기준으로 작성합니다. e.g. feat(applicant): 판매자 신청 항목에 대한 기능 개발

```markdown
init: (프로젝트 초기 생성)
feat: (새로운 기능 추가)
refactor: (기존 코드 개선)
fix: (버그 수정)
docs: (문서 관련)
style: (코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우 -> 스타일 변경)
test: (테스트 관련 코드)
build: (빌드 관련 파일 수정)
ci: (CI 설정 파일 수정)
perf: (성능 개선)
chore: (그 외 자잘한 수정)
rename: (파일 혹은 폴더명 수정/이동)
remove: (파일 혹은 폴더명 삭제)
merge: (파일 병합 관련)
```

* e.g. feat(oauth): 구글 소셜 인증을 위한 링크 생성 기능 구현

* e.g. refactor(member): Member 엔티티 리팩토링

* commit message footer(꼬릿말) 부분에는 `(#{issue number})`을 추가한다.

  * e.g. feat(oauth): JWT 토큰 기능 구현(#123)