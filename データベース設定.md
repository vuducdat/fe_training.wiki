# User table

-------------------------------------------

| カラム名    |     物理名   |      型      |    NULL     |   初期値 |  インディクス |
|:-----------|------------:|:------------:|:-----------:|:--------|:-------------|
| id         |     ID    |     int     |NOT NULL||PK|
| 名前     |      Name |    varchar(80)    |NOT NULL||
| Eメール        |    Email    |     text     |NOT NULL|||
| パスワード      |        Password |     varchar(30)     |NOT NULL||
| ハイスコア         |          Highscore |      int      |NOT NULL|0|
| 性別    |        gender |     varchar(16)     |NOT NULL||
| 年齢         |     age |      int      |NOT NULL|23||


# User Log

-------------------------------------------

| カラム名    |     物理名   |      型      |    NULL     |   初期値 |  インディクス |
|:-----------|------------:|:------------:|:-----------:|:--------|:-------------|
| ID         |     ID    |     int     |NOT NULL||PK|
| ユーザーID     |      user_id |    varchar(30)    |NOT NULL||FK|
| Description        |          log_data |     varchar(200)      |NOT NULL||
| タイム        |    time    |     datetime     |NOT NULL|||


# Goal table

-------------------------------------------

| カラム名    |     物理名   |      型      |    NULL     |   初期値 |  インディクス |
|:-----------|------------:|:------------:|:-----------:|:--------|:-------------|
| ID         |     ID    |     int     |NOT NULL||PK|
| ユーザーID     |      user_id |    varchar(30)    |NOT NULL||FK|
| 質問数        |  number_of_question  |  int    |NOT NULL||
|締切       |    deadline    |     datetime     |NOT NULL|||