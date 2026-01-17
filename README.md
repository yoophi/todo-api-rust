# Todo API Rust

Actix-web을 사용한 간단한 TODO 관리 REST API입니다.

## 기술 스택

- **Rust** (Edition 2021)
- **Actix-web 4.4.0** - 고성능 비동기 웹 프레임워크
- **Serde 1.0.193** - 직렬화/역직렬화
- **Serde JSON 1.0.108** - JSON 지원

## 프로젝트 구조

```
todo-api-rust/
├── src/
│   └── main.rs          # 애플리케이션 로직
├── Cargo.toml           # 프로젝트 매니페스트
├── Cargo.lock           # 의존성 잠금 파일
├── .air.toml            # 개발용 핫 리로드 설정
└── README.md
```

## 설치 및 실행

### 요구사항

- Rust 1.70+ (권장)
- Cargo

### 실행 방법

```bash
# 저장소 클론
git clone <repository-url>
cd todo-api-rust

# 의존성 설치 및 실행
cargo run

# 또는 릴리스 모드로 빌드
cargo build --release
./target/release/todo-api-rust
```

서버는 `http://127.0.0.1:8080`에서 시작됩니다.

### 개발 모드 (핫 리로드)

[air](https://github.com/cosmtrek/air)를 사용한 핫 리로드 개발이 가능합니다:

```bash
air
```

## API 엔드포인트

모든 엔드포인트는 `/v1` 접두사를 사용합니다.

| 메서드 | 엔드포인트 | 설명 |
|--------|------------|------|
| GET | `/v1/todos` | 전체 할 일 목록 조회 |
| POST | `/v1/todos` | 새 할 일 생성 |
| GET | `/v1/todos/{id}` | 특정 할 일 조회 |
| PUT | `/v1/todos/{id}` | 할 일 수정 |
| DELETE | `/v1/todos/{id}` | 할 일 삭제 |

## 데이터 모델

### Todo

```json
{
  "id": 1,
  "title": "study rust",
  "is_completed": false
}
```

### 요청 본문

**생성 (POST /v1/todos)**
```json
{
  "title": "새로운 할 일"
}
```

**수정 (PUT /v1/todos/{id})**
```json
{
  "title": "수정된 제목",
  "is_completed": true
}
```
> 참고: `title`과 `is_completed`는 모두 선택적 필드입니다.

## API 사용 예시

### 전체 할 일 조회

```bash
curl http://127.0.0.1:8080/v1/todos
```

응답:
```json
{
  "todos": [
    {"id": 1, "title": "study rust", "is_completed": false},
    {"id": 2, "title": "study actix_web", "is_completed": false},
    {"id": 3, "title": "deploy todo service", "is_completed": false}
  ]
}
```

### 새 할 일 생성

```bash
curl -X POST http://127.0.0.1:8080/v1/todos \
  -H "Content-Type: application/json" \
  -d '{"title": "learn serde"}'
```

응답:
```json
{
  "todo": {"id": 4, "title": "learn serde", "is_completed": false}
}
```

### 특정 할 일 조회

```bash
curl http://127.0.0.1:8080/v1/todos/1
```

응답:
```json
{
  "todo": {"id": 1, "title": "study rust", "is_completed": false}
}
```

### 할 일 수정

```bash
curl -X PUT http://127.0.0.1:8080/v1/todos/1 \
  -H "Content-Type: application/json" \
  -d '{"is_completed": true}'
```

응답:
```json
{
  "todo": {"id": 1, "title": "study rust", "is_completed": true}
}
```

### 할 일 삭제

```bash
curl -X DELETE http://127.0.0.1:8080/v1/todos/1
```

응답:
```json
{
  "success": true
}
```

## 특징

- **인메모리 저장소**: RwLock을 사용한 스레드 안전 데이터 저장
- **RESTful API**: 표준 HTTP 메서드를 사용한 CRUD 작업
- **JSON 응답**: 모든 응답은 JSON 형식으로 반환
- **비동기 처리**: Actix-web의 비동기 런타임 활용

## 제한사항

- 데이터는 메모리에만 저장되며, 서버 재시작 시 초기화됩니다
- 127.0.0.1에만 바인딩되어 로컬에서만 접근 가능합니다

## 라이선스

MIT
