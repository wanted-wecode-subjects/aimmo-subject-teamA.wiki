
- 원티드 지원 과제 내용 포함

- 게시글 카테고리 (하나의 게시글이 하나의 카테고리)

  - `/api/post/`
  - `/api/category/[카테고리]`

- 게시글 검색

  - `/api/post/search?keyword="[키워드]"`

    

- 대댓글(1 depth)

  - 대댓글 pagination

  - `/api/post/[post_id]/comment?offset=1&limit=10`
    - 댓글 페이지네이션
  - `/api/comment/[comment_id]/comment?offset=1&limit=10`
    - 대댓글 페이지네이션

- 게시글 읽힘 수

  - 소유한 User가 게시글을 읽는 경우 count 수 증가하면 안 됨
    - `/api/post` 에서 viewCount 를 post 정보에 추가.
  - 같은 User가 동일한 게시글을 여러번 읽은 경우 count 수가 증가하면. 안됨
    - DB 테이블을 추가해야하는지 확인.

- Rest API 설계 => Postman 사용법 JSON으로 export 해서 공유하기. 

- Unit Test 

- 1000만건 이상의 데이터를 넣고 성능테스트 진행 결과 필요







