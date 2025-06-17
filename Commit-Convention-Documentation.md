# 🌿 Git 협업 컨벤션

## 📁 브랜치 규칙

### ✅ 형식
[type]/[issue-number]-[kebab-case-description]

예시:
- `feature/12-healthkit-setup`
- `bugfix/45-sync-error`
- `hotfix/73-crash-on-launch`

**type 종류**
- `feature`: 새로운 기능 개발
- `bugfix`: 버그 수정 및 QA 대응
- `hotfix`: 운영 중 긴급 수정

---

## 🔀 브랜치 전략

> GitHub Flow 기반에 `develop` 브랜치를 추가한 확장형 전략

**브랜치 종류**

- `main`: 실제 서비스 배포용
- `develop`: 통합 개발 브랜치
- `feature/*`: 기능 단위 개발 (develop에서 분기 및 병합)
- `bugfix/*`: 버그 수정용 브랜치 (develop에서 분기 및 병합)
- `hotfix/*`: 운영 긴급 수정 (main에서 분기 → main & develop 병합)

**병합 흐름**

- `feature/`, `bugfix/` → `develop`
- `hotfix/` → `main`, 이후 동일 브랜치를 `develop`에도 병합
- `develop` → `main`은 QA 완료 및 릴리즈 시점에만 수행

---

## 📥 Pull Request 규칙

- PR은 **반드시** `main` 또는 `develop` 대상으로 생성
- 직접 `push` 금지, **PR로 병합**
- 리뷰어 **최소 1명 지정**
- 병합 전 **충돌 해결 및 최신화 필수**
- 커밋 메시지에 [Gitmoji](https://gitmoji.dev/) 형식 권장  
  예: `✨ Feat: #123 HealthKit 연동 기능 추가`

---

## ✅ 요약

- 브랜치 이름은 규칙대로: `type/번호-설명`
- 직접 병합 금지, PR로만 작업 병합
- QA 완료 후 `develop` → `main` 병합
- `hotfix`는 `main`과 `develop` 모두에 반영

