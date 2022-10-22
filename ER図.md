```mermaid
erDiagram
  users ||--o{ hands: ""
  questions ||--o{ choices: ""
  
  users {
  }

  hands {
  }

  questions {
    bigint id
    string content
    datetime created_at
    datetime updated_at
  }

  choices {
    bigint id
    bigint question_id
    string content
    boolean is_correct
    datetime created_at
    datetime updated_at    
  }
```