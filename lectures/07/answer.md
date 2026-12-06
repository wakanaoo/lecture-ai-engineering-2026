# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```
# aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }

```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`："E3O1GNHEBZX25B"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```
2026-12-06T07:25:11.836000+00:00 2026/12/06/[$LATEST]bb8bfc23b30e49bab4dd329524435c9d Using model: us.amazon.nova-lite-v1:0
2026-12-06T07:25:12.776000+00:00 2026/12/06/[$LATEST]bb8bfc23b30e49bab4dd329524435c9d Bedrock response: {"output": {"message": {"content": [{"text": "你好！如果你有任何问题或者需要帮助的地方，请告诉我。无论是关于学习、工作、生活中的问题，还是其他方面的困惑，我都会尽力提供帮助。你现在有什么具体的问题或者需要讨论的话题吗？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 1, "outputTokens": 95, "totalTokens": 96, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T07:25:12.778000+00:00 2026/12/06/[$LATEST]bb8bfc23b30e49bab4dd329524435c9d REPORT RequestId: 3ce08a99-7315-4f99-bc1b-59e5cca7809b       Duration: 2704.97 ms       Billed Duration: 3040 ms        Memory Size: 128 MB     Max Memory Used: 90 MB     Init Duration: 334.25 ms
2026-12-06T07:25:21.881000+00:00 2026/12/06/[$LATEST]bb8bfc23b30e49bab4dd329524435c9d Using model: us.amazon.nova-lite-v1:0
2026-12-06T07:25:23.127000+00:00 2026/12/06/[$LATEST]bb8bfc23b30e49bab4dd329524435c9d Bedrock response: {"output": {"message": {"content": [{"text": "目前是我的服务器时间。由于我的系统时间可能与你所在的地区时间有所不同，具体的当前时间需要你参考你所在地区的时间。如果你想知道具体的时间，可以使用你的设备上的时钟或者搜索引擎来查询当地的时间。如果你有其他问题或者需要进一步的帮助，请告诉我！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 104, "outputTokens": 114, "totalTokens": 218, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T07:25:23.137000+00:00 2026/12/06/[$LATEST]bb8bfc23b30e49bab4dd329524435c9d REPORT RequestId: 60f6ca9b-09c2-4502-a320-619da1d724d0       Duration: 1255.27 ms       Billed Duration: 1256 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-06T07:25:36.434000+00:00 2026/12/06/[$LATEST]bb8bfc23b30e49bab4dd329524435c9d Using model: us.amazon.nova-lite-v1:0
2026-12-06T07:25:37.531000+00:00 2026/12/06/[$LATEST]bb8bfc23b30e49bab4dd329524435c9d Bedrock response: {"output": {"message": {"content": [{"text": "对不起，我无法实时获取当前的天气信息。如果你需要了解具体地区的天气情况，可以使用以下几种方法：\n\n1. **天气应用**：使用手机或电脑上的天气应用程序，输入你所在的城市名称。\n2. **搜索引擎**：在搜索引擎中输入“[你所在的城市] 天气”，比如“北京 天气”或“纽约 天气”。\n3. **气象网站**：访问一些气象网站，如中国的“中央气象台”或国际的“Weather.com”。\n\n这些方法都可以提供你所在地区的最新天气情况。希望你有一个愉快的一天！如果你有其他问题或需要进一步的帮助，请告诉我。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 229, "outputTokens": 226, "totalTokens": 455, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T07:25:37.533000+00:00 2026/12/06/[$LATEST]bb8bfc23b30e49bab4dd329524435c9d REPORT RequestId: e464df28-0940-444a-b07c-93d4a0c1052e       Duration: 1099.59 ms       Billed Duration: 1100 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-06T07:25:49.966000+00:00 2026/12/06/[$LATEST]bb8bfc23b30e49bab4dd329524435c9d Using model: us.amazon.nova-lite-v1:0
2026-12-06T07:25:50.961000+00:00 2026/12/06/[$LATEST]bb8bfc23b30e49bab4dd329524435c9d Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、リアルタイムの天気情報を提供することはできません。具体的な地域の天気状況を知りたい場合は、以下の方法をご利用ください：\n\n1. **天気アプリ**: スマートフォンやコンピューターの天気アプリを開き、お住まいの都市名を入力してください。\n2. **検索エンジン**: 検索エンジンに「[お住まいの都市] 天気」と入力してください。例えば、「東京 天気」や「ニューヨーク 天気」などです。\n3. **気象ウェブサイト**: 気象庁のウェブサイトやWeather.comなどの気象ウェブサイトにアクセスしてください。\n\nこれらの方法で、お住まいの地域の最新の天気情報を入手できます。良い一日をお過ごしください！他に質問や必要な情報があれば、どうぞお知らせください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 464, "outputTokens": 179, "totalTokens": 643, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T07:25:50.963000+00:00 2026/12/06/[$LATEST]bb8bfc23b30e49bab4dd329524435c9d REPORT RequestId: ac7fba0d-d786-456c-8b1f-37387a71a3ea       Duration: 996.78 msBilled Duration: 997 ms Memory Size: 128 MB     Max Memory Used: 90 MB

```

- 気づき・疑問：
ログイン前だと、401で拒否された。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- AI ツールを使った箇所と、自分で確かめた範囲：
チャットに相談しながらエージェントの実行を進めていった。
最大60回の実際のLambda呼び出しについて、料金が発生する可能性があったので、「Amazon Bedrock の料金: https://aws.amazon.com/bedrock/pricing/」ここのチャットで質問して確かめた。
- 気づき・疑問：失敗しないように、承認の前に報告させて確認してから承認するようにした。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
index.py の maxTokens: 512 を maxTokens: 128 に変更
copilotと相談して、回答の長さを変更することにした。128が512と比較しやすいため。
- plan の差分（最後の行と、変わるリソース）：Plan: 0 to add, 1 to change, 0 to destroy.
# aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
      ~ last_modified                  = "2026-12-06T07:00:26.952+0000" -> (known after apply)
      ~ source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM=" -> "zfhPkzb29ii0QVMwnxWA9SdK724P7/P8LrQeS4nehzY="
        tags                           = {}
        # (30 unchanged attributes hidden)

        # (4 unchanged blocks hidden)
    }
- 変更の前後の結果（同じ質問での違い）：
質問は『おすすめの温泉を教えて』
変更前『おすすめの温泉を紹介すると、日本にはたくさんの素晴らしい温泉があります。それぞれの地域の特色や特徴があるので、目的や好みに合わせて選ぶことができます。以下にいくつかの有名な温泉地を紹介します：

1. **箱根温泉（神奈川県）**：東京から比較的近いため、日帰り温泉にも適しています。様々な種類の温泉が楽しめ、自然に囲まれた静かな環境が特徴です。

2. **熱海温泉（静岡県）**：海辺に近いため、海の幸を楽しみながら温泉に浸かることができます。豪華な旅館も多く、リゾート感覚で楽しめます。

3. **草津温泉（群馬県）**：日本で最も有名な温泉の一つで、泉質が非常に優れています。露天風呂が多く、美しい自然の中で温泉を楽しむことができます。

4. **別府温泉（大分県）**：地獄めぐりとして知られ、ユニークな温泉を楽しむことができます。様々な温泉地があり、それぞれに特徴があります。

5. **有馬温泉（兵庫県）**：関西圏で最も有名な温泉の一つで、金泉と銀泉が楽しめます。温泉街には多くの湯宿があり、歴史ある温泉地として知られています。

6. **雲仙温泉（長崎県）**：活火山「雲仙普賢岳」の麓にある温泉で、地獄温泉が有名です。美しい自然と温泉が楽しめる人気の温泉地です。

7. **大湯温泉（秋田県）**：日本三大奇観の一つ「大湯環状列石」が特徴的で、雄大な自然の中で温泉を楽しむことができます。

これらの温泉地はそれぞれに特徴があり、旅行の目的や好みによって選ぶことができます。温泉旅行を楽しむ際は、事前に予約や確認をしておくことをおすすめします。また、それぞれの温泉地には様々な旅館やホテルがありますので、口コミや評価も参考にしてみてください。

また、温泉旅行をより充実させるためには、温泉以外にも地域のグルメや観光スポットを楽しむことをおすすめします。それぞれの地域の文化や歴史も深く味わうことができるでしょう。』
変更後『もちろんです！日本には数多くの素晴らしい温泉がありますが、その中でも特におすすめの温泉をいくつか紹介します。

### 1. **箱根温泉（神奈川県）**

箱根は東京からアクセスが良く、日帰りで楽しめる温泉地として人気です。強羅ホテルや箱根小涌谷温泉、大涌谷など、様々な温泉宿があります。特に強羅ホテルは庭園露天風呂で有名です。

### 2. **別府温泉（大分県）**

別府は「地獄めぐ』
- 戻し方と、戻した結果：
index.py の maxTokens: 128 を maxTokens: 512 に変更
cd simplechat/terraform
terraform plan -out=day7.tfplan
で、差分を確認。
terraform apply day7.tfplan

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Gemini API 
- API の仕様（認証・リクエストとレスポンスの形）：
Gemini APIの generateContent にHTTPS POSTでリクエストした。認証には x-goog-api-key ヘッダーを使い、APIキーはAWS Secrets Managerに保存してLambdaから取得した。リクエスト本文は contents の中に会話履歴を入れ、各発言を role（user または model）と parts のテキストで表した。生成設定は generationConfig に指定した。返答は candidates[0].content.parts[0].text から取り出し、トークン数は usageMetadata で確認した。
- API キーの渡し方：
APIキーはAWS CLIでSecrets Managerに保存した。TerraformではシークレットのARNだけを参照し、Lambdaの実行ロールにそのシークレットの読み取り権限を付与した。Lambdaは環境変数で受け取ったARNを使ってキーを取得し、x-goog-api-key ヘッダーに設定した。
- 観測した失敗と、その原因・修正の根拠：観測した失敗はなし。
- 動作の結果（Lambda のログなど）：
『こんにちは』→『こんにちは！何かお手伝いできることはありますか？』
『おすすめの温泉を教えて』→『温泉ですね！日本には素晴らしい温泉がたくさんあるので、お好みの雰囲気や目的に合わせていくつかおすすめをご紹介しますね。

以下の中から、気になるジャンルはありますか？

1. **一度は行きたい！王道の日本名湯**

* **草津温泉（群馬県）：** 日本屈指の名湯。「湯畑」の温泉街の雰囲気が最高で、酸性度の高いお湯は効能抜群です。

* **道後温泉（愛媛県）：** 日本最古級の温泉の一つ。国の重要文化財である「道後温泉本館」は歴史を感じる美しさです。

* **有馬温泉（兵庫県）：** 関西の奥座敷。鉄分と塩分を含んだ茶褐色の「金泉」が体の芯まで温まります。

2. **大自然を満喫！絶景露天風呂**

* **乳頭温泉郷（秋田県）：** ブナの森の中に点在する秘湯。特に「鶴の湯」の乳白色の露天風呂は風情満点です。

* **黒川温泉（熊本県）：** 温泉街全体が一つの旅館というコンセプト。入札手形を買って、趣き異なる露天風呂の湯めぐりが楽しめます。

3. **アクセスの良いリゾート温泉**

* **箱根温泉（神奈川県）：** 東京から約1,500円で行けて、美術館、グルメ、芦ノ湖など観光も充実しています。

* **熱海温泉（静岡県）：** 海の幸が美味しく、花火大会も有名。レトロな街並みと新しいカフェが混ざる人気の温泉地です。

ちなみに、**「関東から近いところ」「料理が美味しいところ」「のんびり秘湯に行きたい」「予算〇万円くらい」**などのご希望があれば、さらに絞り込んでおすすめできますよ！どのような温泉がお好きですか？

』
2026-12-06T09:18:06.642000+00:00 2026/12/06/[$LATEST]81d844a6f829407ba2e8e3711c974019 Gemini usage: {"promptTokenCount": 2, "candidatesTokenCount": 11, "totalTokenCount": 13, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 2}], "serviceTier": "standard"}
2026-12-06T09:21:49.327000+00:00 2026/12/06/[$LATEST]81d844a6f829407ba2e8e3711c974019 Gemini usage: {"promptTokenCount": 2, "candidatesTokenCount": 11, "totalTokenCount": 13, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 2}], "serviceTier": "standard"}
@wakanaoo ➜ /workspaces/lecture-ai-engineering-2026/simplechat/terraform (lec07) $ aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 10m   --filter-pattern '?"Gemini usage"'
2026-12-06T09:31:29.243000+00:00 2026/12/06/[$LATEST]5e7542872a57475b9dfef82efd525beb Gemini usage: {"promptTokenCount": 20, "candidatesTokenCount": 418, "totalTokenCount": 438, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 20}], "serviceTier": "standard"}
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：
Apply complete! Resources: 0 added, 1 changed, 1 destroyed.
Using model: us.amazon.nova-lite-v1:0

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
30回テストし、Greenの応答が3件以上あることを確認する。Greenでエラーが0件で、回答が質問に沿っており、処理時間の中央値がBlueの2倍以内なら切り替える。エラーが出る、回答が不適切、または処理時間が2倍を超える場合はBlueに戻す。30回でGreenが3件未満なら、最大60回まで追加する。それでも3件に届かなければ判断材料不足として切り替えず、Blueを維持する。
- 2-1 Green の変更：
terraform.tfvars の model_id を us.amazon.nova-lite-v1:0 から us.amazon.nova-micro-v1:0 に変更し、Green（2）を作成
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
エイリアス化　Apply complete! Resources: 0 added, 2 changed, 0 destroyed.
カナリア　？
切り替え　Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
切り戻し　Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
     27 1
      3 2
（30回中、Blueのバージョン1が27回、Greenのバージョン2が3回実行）
ログでも、バージョン1は nova-lite、バージョン2は nova-micro と確認できた。
- 2-1 切り替えたか、切り戻したか、その理由：
Greenは決めた基準を満たしたため、一度バージョン2へ全体切り替えした。その後、演習の切り戻しを確認するため、バージョン1へ戻した。
- 2-1 切り戻しにかかった時間：未計測
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
AWS CLIでliveの向き先をバージョン2に変更した。terraform planでは function_version = "2" -> "1"、Plan: 0 to add, 1 to change, 0 to destroy. と表示された。設定に合わせることにし、planを適用してliveをバージョン1に戻した。
- 2-2 使った AI と、指示（貼り付け）：
VS Code の GitHub Copilot のエージェントモード

simplechat の Lambda を、エイリアス live の重み付けで Blue/Green に切り替える作業を手伝ってください。
作業するディレクトリは simplechat/terraform です。手順は lectures/07/problem.md の「2-1」と同じです。

2-1ではモデルをNova LiteからNova Microに変更しました。今回はそれとは別の変更として、simplechat/lambda/index.py の maxTokens を 512 から 16 に変更してください。モデルは us.amazon.nova-lite-v1:0 のままにしてください。この変更は、Greenの回答が途中で切れるかを確認するためのものです。

判断の基準：
- 合計30回テストし、Greenの応答が3件以上あることを確認する。30回で3件未満なら、最大60回まで追加する。
- BlueとGreenそれぞれのリクエスト数、エラー数、コールドスタートを除いた処理時間の中央値を比較する。
- Greenの回答が質問に沿っていて、途中で切れていないことを確認する。CloudWatch Logsで stopReason が max_tokens になったGreenの応答があれば、途中で切れたものとして扱う。
- Greenでエラーが0件、回答が途中で切れず、処理時間の中央値がBlueの2倍以内なら切り替えを提案する。
- それ以外の場合はBlueへの切り戻しを提案する。Greenの回答が途中で切れていた場合は、ほかの基準を満たしていても切り戻しを提案する。

次のルールを必ず守ってください。
- 作業開始前に、Terraformの設定とliveエイリアスの現在の状態を読み取り専用で確認してください。想定外の差分や状態の不一致があれば、変更せずに報告して止まってください。
- 次の3か所では必ず作業を止め、私が「承認」と書くまで先に進まないでください。
  1. Greenを出すterraform applyの前：planの内容と、適用するplanファイル名を報告する。
  2. カナリア確認のあと：バージョンごとのリクエスト数・エラー数・処理時間・回答の途中切れを表にし、切り替えか切り戻しかを理由とともに提案する。
  3. 切り替えまたは切り戻しのterraform applyの前：planの内容と、適用するplanファイル名を報告する。
- terraform applyには、私がその場で承認したplanファイルだけを渡してください。承認を得た後も、必ずそのplanファイルを指定してください。-auto-approveは使わないでください。
- terraform destroy、terraform stateのコマンド、force-unlock、Terraformを通さないAWS設定変更はしないでください。
- 変更してよいファイルは terraform.tfvars と、Greenの変更に必要な simplechat/lambda/index.py だけです。ほかのファイルを変更する必要が出たら、変更前に止まって確認してください。
- アカウントID・メールアドレス・トークンを報告に書かないでください。
- 分からないこと、想定と違うことがあれば、推測で進めずに止まって質問してください。
- 2-2 ① デプロイの報告と、自分の判断：
「承認前に、planのLambdaバージョンとliveエイリアスの該当箇所を示してください。
現在のliveエイリアスのバージョン・重みと、適用後のBlue/Greenのバージョン・重みを確認したいです。」
「適用後の確認として、読み取り専用で次を報告してください。

liveエイリアスのFunctionVersion
RoutingConfigに設定されたGreenのバージョン番号と重み
新しく発行されたLambdaバージョン番号
AWS設定の変更や再applyはしないでください。アカウントIDなどは報告に含めないでください。」
liveのFunctionVersion（Blue）: 1
RoutingConfigのGreen: バージョン4、重み0.1（10%）
新しく発行されたLambdaバージョン: 4
AIは、Lambdaを更新して新しいバージョンを作り、Blueに90%、Greenに10%の割合でリクエストを流すplanだと報告した。新しく作るリソースや削除するリソースはなく、変更は2件だった。まず10%だけGreenを試す内容だと確認してplanの適用を承認した。適用後、Blueはバージョン1、Greenはバージョン4と確認できた。
- 2-2 ② カナリアの状況の報告と、自分の判断：
バージョン | リクエスト数 | エラー数 | コールドスタート数 | 温スタート処理時間の中央値
Blue (1) | 25 | 0 | 1 | 1,319.86 ms
Green (4) | 5 | 0 | 1 | 454.27 ms
AIの報告『CloudWatch LogsでstopReason=max_tokensのGreen応答を5件確認しました。Greenの回答も「おすすめの」「以下に」などで終わり、途中で切れていました。
処理時間とエラー数は基準内ですが、途中切れが1件でもあれば切り戻す基準に該当するため、Blue（バージョン1）への切り戻しを提案します』
自分の判断→AIの報告の通り、判断基準の”途中切れが1件でもあれば切り戻す”という基準に従い、切り戻す。
- 2-2 ③ 切り替えの報告と、自分の判断：
AIの報告・planの内容『Greenバージョン4への重み付け10%を削除し、Blueバージョン1のみ（100%）にする内容』
AIの報告・完了『切り戻しが完了しました。承認済みのday7-rollback.tfplanを適用し、0 added, 1 changed, 0 destroyedでした。

読み取り専用確認の結果、liveはバージョン1を指し、RoutingConfigはありません。Blueへの切り戻しを確認しました。』
完了を確認した。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：
AIはAWS CLIの認証がないと分かったとき、作業を進めずに認証を求めた。stopReasonの確認方法が不足していたため、確認を追加して修正版を使った。確認した範囲では、承認前にAWS設定を変更するなどのルール違反はなかった。
2-1は自分でモデルをNova LiteからNova Microに変えて作業したが、2-2はAIに作業と集計を行わせ、各段階のplanや結果を確認して判断した。
## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 
- `terraform destroy` の最後の行：Destroy complete! Resources: 37 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット *** を削除しました。
