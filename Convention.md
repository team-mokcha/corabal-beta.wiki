# 각종 컨벤션 등 규칙과 관련 페이지입니다.

## 이슈와 연동되는 브랜치 만들기

① 기존 이슈의 번호를 확인한다. (또는 새로운 이슈가 있다면 등록한다)

② 로컬 저장소에 새로운 브랜치를 생성한다. 형식은 `이슈 번호-[feat/refactor/fix/chore]_[설명]`. 
  - `24-feat_goal`, `32-feat_settingGoal` 

③ 이슈에 적어둔 목표를 해결한다. (오직 이슈에 적힌 내용만 작업한다)

④ 작업을 테스트하여 제대로 완료 됐는지 확인한다.

⑤ 수정 사항을 커밋하고 푸시한다. (github이 커밋을 추적할 수 있도록 커밋 메시지 안에 이슈 번호를 적어야 한다)
  - `git commit -m "[#24] feat: Update goal"`
  - `git commit` 시에는 **커밋 제목에 이슈 번호**가 들어가도록 한다.

⑥ 작업이 잘 완료됐다면 작업 브랜치를 `develop` 브랜치에 병합한다.

⑦ 이슈에 모든 내용이 잘 기록됐는지 확인하고 이슈를 닫는다.

[참고 링크](https://www.huskyhoochu.com/issue-based-version-control-201/)



## 폴더 구조 및 파일명 컨벤션
1. `screens` 폴더에는 스크린만 남기기
2. 해당 `screens` 안에 너무 많은 내용이 들어가서 파일 분리해야 할 경우, `components` 폴더 안에서 분리하기
3. `services` 폴더 안의 네이밍 컨벤션: `xxxx-serviece.tsx`

[참고 링크](https://github.com/team-mokcha/corabal-beta/discussions/22#discussioncomment-1330695)