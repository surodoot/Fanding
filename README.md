# 경제 리포트 자동 생성 플랫폼

AI 기반으로 기업 분석 리포트와 경제 칼럼을 자동 생성하는 백엔드 플랫폼입니다.

## 주요 기능

### 🏢 기업 리포트 생성
- **다중 데이터 소스 지원**: ROIC.ai API 또는 SEC API 선택 가능
- **ROIC.ai**: 실시간 재무 지표, 업계 비교 분석
- **SEC API**: 공식 SEC 서류, 10-K/10-Q 리포트, 규제 준수 데이터
- Google SERP API를 통한 뉴스 및 시장 데이터 수집
- OpenAI ChatGPT Function Calling을 활용한 AI 분석
- 투자 인사이트 및 권고 생성

### 📝 경제 칼럼 생성
- 주제와 관점 입력 기반 칼럼 자동 생성
- 시장 데이터 및 경제 지표 통합 분석
- 전문적이고 읽기 쉬운 형태의 콘텐츠 생성

## API 엔드포인트

### 기업 리포트 생성 (ROIC 데이터)
```
POST /api/reports/company
```
```json
{
  "symbol": "TSLA",
  "companyName": "Tesla Inc",
  "options": {
    "dataSource": "roic",
    "includeNews": true,
    "newsLimit": 10,
    "analysisDepth": "detailed",
    "includeIndustryComparison": true
  }
}
```

### 기업 리포트 생성 (SEC 데이터)
```
POST /api/reports/company
```
```json
{
  "symbol": "TSLA",
  "companyName": "Tesla Inc",
  "options": {
    "dataSource": "sec",
    "includeNews": true,
    "includeFilings": true,
    "filingsLimit": 5,
    "analysisDepth": "comprehensive"
  }
}
```

### 경제 칼럼 생성
```
POST /api/reports/column
```
```json
{
  "topic": "전기차 시장의 미래",
  "viewpoint": "기술 발전과 환경 규제로 인해 전기차 시장이 급성장할 것이다",
  "includeMarketData": true,
  "includeEconomicData": true
}
```

### 리포트 상태 확인
```
GET /api/reports/status/:reportId
```

### 데이터 소스 조회
```
GET /api/reports/data-sources
```

### 데이터 소스 추천
```
GET /api/reports/data-source-recommendation/:symbol?analysisType=investment
```

### 사용 가능한 지표 조회
```
GET /api/reports/metrics
```

## 설치 및 실행

### 1. 의존성 설치
```bash
npm install
```

### 2. 환경 변수 설정
`.env` 파일에 API 키들을 설정하세요:
```env
OPENAI_API_KEY=your_openai_api_key
ROIC_API_KEY=your_roic_api_key     # 선택사항
SEC_API_KEY=your_sec_api_key       # 선택사항 (ROIC와 중 하나 필수)
SERPAPI_API_KEY=your_serpapi_key
```

### 3. 서버 실행
```bash
# 개발 모드
npm run dev

# 프로덕션 모드
npm start
```

## 프로젝트 구조

```
src/
├── controllers/        # API 컨트롤러
├── services/          # 비즈니스 로직 서비스
│   ├── roicService.js     # ROIC.ai API 연동
│   ├── serpService.js     # Google SERP API 연동
│   ├── aiService.js       # OpenAI API 연동
│   └── reportService.js   # 리포트 생성 서비스
├── middleware/        # Express 미들웨어
├── routes/           # API 라우트 정의
└── server.js         # 메인 서버 파일
```

## 주요 기술 스택

- **Node.js** & **Express.js**: 백엔드 프레임워크
- **OpenAI GPT-4**: AI 분석 및 콘텐츠 생성
- **ROIC.ai API**: 기업 재무 데이터
- **Google SERP API**: 뉴스 및 시장 정보
- **Joi**: 입력 검증
- **Express Rate Limit**: API 요청 제한

## 보안 및 성능

### 보안
- Helmet.js를 통한 보안 헤더 설정
- CORS 설정
- 입력 검증 및 에러 핸들링

### 성능
- Rate Limiting 적용
- 병렬 API 호출 최적화
- 캐싱 메커니즘

## API 응답 예시

### 기업 리포트 응답
```json
{
  "success": true,
  "data": {
    "reportId": "RPT_1234567890_abc123",
    "company": {
      "symbol": "TSLA",
      "name": "Tesla Inc",
      "industry": "Automotive"
    },
    "executive_summary": "Tesla의 최근 재무 성과는...",
    "financial_analysis": {
      "overview": "재무 분석 요약",
      "key_metrics": {...},
      "insights": [...]
    },
    "investment_insights": {
      "recommendation": "buy",
      "opportunities": [...],
      "risks": [...]
    }
  }
}
```

## 환경 변수

| 변수명 | 설명 | 필수 여부 |
|--------|------|-----------|
| `OPENAI_API_KEY` | OpenAI API 키 | ✅ |
| `ROIC_API_KEY` | ROIC.ai API 키 (선택사항) | ❌ |
| `SEC_API_KEY` | SEC API 키 (선택사항) | ❌ |
| `SERPAPI_API_KEY` | SerpAPI 키 | ✅ |
| `PORT` | 서버 포트 (기본값: 3000) | ❌ |
| `NODE_ENV` | 환경 모드 | ❌ |

**주의**: ROIC API와 SEC API 중 최소 하나의 API 키는 설정되어야 합니다.

## 향후 계획

- [ ] 실시간 데이터 스트리밍
- [ ] 리포트 템플릿 커스터마이징
- [ ] 다국어 지원
- [ ] 차트 및 그래프 생성
- [ ] 이메일 리포트 전송
- [ ] 사용자 인증 및 권한 관리