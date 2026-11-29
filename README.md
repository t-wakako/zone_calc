# zone_calc
##露出計の測定値から絞り、シャッターの組み合わせを表示します。
##Classic Meterはpentax等です。ModernはSekonic等です。
##Modernの時は実効感度を変えても、絞り、シャッターの組み合わせは変わりません。メモ用途です。


##11/3の機能追加

以下のように呼び出した時
https://t-wakako.github.io/zone_calc/index.html?ev=xx.xx
modernモードでev値を設定して表示する。
ただし、計算に使用するev値はこれまで同様1/3段単位
また、evパラメタを使用した場合、アプリに戻れるボタンが表示されるようにする。

<メモ>
iPhoneアプリ側の設定
Xcodeでアプリのターゲットを選択し、次の設定を行います。
Target → Info → URL Types
例えば次のように登録します。
項目	設定値
Identifier	com.example.spotmeter
URL Schemes	spotmeter
Role	Editor
これにより、次のURLでアプリを開けるようになります。
spotmeter://return

SwiftUIアプリでは、必要に応じて次のように受信できます。
.onOpenURL { url in
    if url.scheme == "spotmeter",
       url.host == "return" {
        // スポットメーター画面に戻す
    }
}

##11/4の機能追加
パメラタ追加、iso、note、fそれぞれ開く時に選択状態になるようにした。
アプリ戻る時にパラメタの内容を渡せるようにした。

##11/6の機能追加
Modernモードで実行感度の入力欄を廃止、代わりに露出補正を-3.0～+3.0で入力できるようにした。
アプリに渡せる値に以下を追加
s シャッタースピード 文字形式
comp 露出補正値

##11/23の機能追加
露出補正を-4.0～+3.0で入力できるようにした。
アプリに渡せる値に以下を追加
originalEv アプリから引数で渡された元のev

##11/29の機能追加
引数をつけて呼び出した時はModernモード固定にする、モード切り換えボタンも表示しない。
引数にlangを追加、jaは日本語表示、enは英語表示、指定なしの場合はja

##11/29の修正
記号の文字化けを防ぐため、テキスト表示を指定するUnicodeの異体字セレクタ（U+FE0E）を追加

