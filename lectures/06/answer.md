# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：[tool call] glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：[tool call] fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：[tool call] aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
[tool call] aws_aws___search_documentation({'search_phrase': 'What is versioning in Amazon S3', 'topics': ['general']})


- 気づき・疑問：MCPを利用すると、自分で作ったサーバーだけでなく、一般に公開されているサーバーや外部で動いているサーバーもエージェントから利用できることが分かった。特に、設定ファイルに接続先を追加するだけで、fetchやAWSのツールを利用できたことが印象的だった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：app/mcp_server.py に server.tool()(tools.get_lecture_summary) を追加し、講義の要点を取得するツールをMCPサーバーに公開した。
- 結果：エージェント側のコードや設定を変更せずに、glossary_get_lecture_summary がツール一覧に追加された。「第2回では何を学びますか？」という質問で実際にツールが呼び出され、第2回の講義内容を取得できた。また、pytestを実行し、22件すべてのテストが成功した。
- 気づき・疑問：
MCPでは、サーバー側でツールを公開することで、エージェント側のコードを変更せずに新しい機能を追加できることが分かった。