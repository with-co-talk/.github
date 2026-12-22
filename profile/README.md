# Co-Talk

> 대화에 집중한 커뮤니케이션 플랫폼

## 🌟 Co-Talk이란?

Co-Talk은 **대화에 집중한 커뮤니케이션 플랫폼**입니다. 불필요한 기능 없이 진정한 대화 경험을 제공합니다.

### Co-Talk의 의미

- **Co**uple Talk - 커플 간의 깊은 대화와 소통
- **Co**mmunity Talk - 공통 관심사를 가진 집단 간의 의미 있는 대화  
- **Co**-work Talk - 협업과 업무를 위한 효율적인 커뮤니케이션
- **Co**mmunication Talk - 모든 형태의 커뮤니케이션

## 💡 핵심 가치

- **대화 집중**: 불필요한 기능 없이 대화에만 집중하는 깔끔한 인터페이스
- **의미 있는 관계**: 특정 목적을 가진 관계에서의 진정한 커뮤니케이션
- **실시간성**: 즉각적이고 자연스러운 대화 흐름
- **안정성**: 메시지 손실 없는 신뢰할 수 있는 통신

## 🎯 타겟 사용자

- **커플**: 깊은 대화와 소통을 중시하는 커플
- **특정 목적 집단**: 공통 관심사나 목표를 가진 소규모 그룹
- **협업 팀**: 업무나 프로젝트를 위한 효율적인 소통이 필요한 팀
- **대화 중심 사용자**: 메신저의 복잡한 기능보다 대화 자체에 집중하고 싶은 사용자

## ✨ 주요 기능

- **실시간 채팅**: 1:1·그룹 채팅, 안 읽은 인원 수, 입력 중 표시(설정에서 켜기)
- **메시지**: 이모지 리액션, 전달, 기기에 저장된 메시지 검색, 링크 미리보기
- **미디어 공유**: 사진·동영상·파일 전송, 채팅방 미디어 모아보기
- **친구**: 친구 요청·수락, 숨김, 차단
- **알림과 보안**: 푸시 알림, 생체 인증 앱 잠금, 서버에 저장되는 메시지 본문 AES-256 암호화

## 📱 다운로드

- [App Store](https://apps.apple.com/kr/app/co-talk/id6758565166)

Android, macOS, Windows도 같은 Flutter 코드베이스로 개발하고 있습니다.

## 🛠 기술 스택

| 영역 | 기술 |
|------|------|
| 앱 | Flutter, BLoC, Drift, STOMP |
| 백엔드 | Java 25, Spring Boot 3.5, WebSocket(STOMP), JPA + QueryDSL |
| 데이터 | PostgreSQL 16, Redis 7, MinIO |
| 모니터링 | Prometheus, Grafana, Loki, Zipkin |
| 배포 | GitHub Actions, Docker Compose (카나리 배포) |

백엔드는 헥사고날 아키텍처, 앱은 클린 아키텍처를 따릅니다.

## 📦 레포지토리

| 레포지토리 | 설명 |
|------|------|
| [co-talk](https://github.com/with-co-talk/co-talk) | 백엔드 API·실시간 메시징 서버 |
| [co-talk-flutter](https://github.com/with-co-talk/co-talk-flutter) | iOS·Android·macOS·Windows 앱 |
| [co-talk-docs](https://github.com/with-co-talk/co-talk-docs) | 기획·설계·API 문서 |

## 📚 문서

- [문서 사이트](https://with-co-talk.github.io/co-talk-docs/)
- [PRD (Product Requirements Document)](https://with-co-talk.github.io/co-talk-docs/PRD)
- [아키텍처](https://with-co-talk.github.io/co-talk-docs/architecture/)
- [API 문서](https://with-co-talk.github.io/co-talk-docs/api/)
- [기술 결정 기록](https://with-co-talk.github.io/co-talk-docs/decisions/)

## 🚀 현재 상태

2026년 4월 App Store에 출시해 운영 중입니다.

---

**Co-Talk** - Meaningful conversations, meaningful connections.
