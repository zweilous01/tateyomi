# 作り方の資料：ページ移動のかくつき・ペンが飛ぶ問題（2026-12-01）

目的：全ページを縦につなげた表示で「ページ移動がかくつく」「ペンが別の所へ飛ぶ」（ジヘッドさんの報告）の原因になりやすい作りと、公開アプリの避け方を集める。
書き方：`- 事実｜根拠の種類｜資料のURL｜日付`。根拠「読んだ（ソース）」＝公開されているソースコードを実際に読んで確かめたもの。資料が1つだけの行は行末に「資料1つ」。

## 1. 公開アプリの作り（アプリごと）

### Kleki（中身の名前は Klecks。ソース公開）
- Kleki のソースは GitHub の bitbof/klecks で公開されている（README から kleki.com へリンク）｜読んだ（ソース）｜https://github.com/bitbof/klecks｜2026-12-01｜資料1つ
- 画面に見えている大きさの canvas を1枚だけ置き、そこへ絵（レイヤーを重ねた結果）を「位置・拡大率・回転」をかけて描き直す作り。絵そのものの canvas を CSS で拡大して並べる作りではない｜読んだ（ソース：project-viewport.ts の canvas を表示の幅×高さで作る部分）｜https://github.com/bitbof/klecks/blob/main/src/app/script/klecks/ui/project-viewport/project-viewport.ts｜2026-12-01｜資料1つ
- 描き直しは requestAnimationFrame（画面の書き換え1回ごとの呼び出し）のループで、「描き直しが必要」の印が立ったときだけ行う。拡大・移動は目標の位置へ少しずつ近づける｜読んだ（ソース：easel.ts の renderLoop と doRender）｜https://github.com/bitbof/klecks/blob/main/src/app/script/klecks/ui/easel/easel.ts｜2026-12-01｜資料1つ
- 指で投げたときの慣性スクロールも、ブラウザに任せず自前で計算している（inertia-scrolling.ts）｜読んだ（ソース）｜https://github.com/bitbof/klecks/blob/main/src/app/script/klecks/ui/easel/inertia-scrolling.ts｜2026-12-01｜資料1つ
- 描く面（easel）は touch-action を none にして、ブラウザのスクロール・拡大を止めている｜読んだ（ソース：easel.ts の touchAction: 'none'）｜https://github.com/bitbof/klecks/blob/main/src/app/script/klecks/ui/easel/easel.ts｜2026-12-01｜資料1つ
- getCoalescedEvents（まとめられた途中の点）があれば使い、各点の移動量を自分で計算している（ブラウザの movementX を信用しない）｜読んだ（ソース：pointer-listener.ts）｜https://github.com/bitbof/klecks/blob/main/src/app/script/bb/input/pointer-listener.ts｜2026-12-01｜資料1つ｜確かめ不可（開けない）
- iPad でペンの pointermove が「同じ位置・同じ時刻」で重ねて来ることがあり、それを捨てている（コメント「ipad likes to do this」）｜読んだ（ソース：pointer-listener.ts）｜https://github.com/bitbof/klecks/blob/main/src/app/script/bb/input/pointer-listener.ts｜2026-12-01｜資料1つ
- ペンで描いている最中に「マウス」として来た遅れたイベントが、ペンの線を終わらせないようにしている（Android の Firefox 向けのコメント）｜読んだ（ソース：pointer-listener.ts）｜https://github.com/bitbof/klecks/blob/main/src/app/script/bb/input/pointer-listener.ts｜2026-12-01｜資料1つ
- Apple Pencil の筆圧の直し：「強く押さないと1にならない」「pointerdown の筆圧がいつも同じ値」の2つを補正する部品（PressureNormalizer）がある。押し始めの決まった値は0として扱い、ほかは2倍（上限あり）にする｜読んだ（ソース：pressure-normalizer.ts）｜https://github.com/bitbof/klecks/blob/main/src/app/script/bb/input/pressure-normalizer.ts｜2026-12-01｜資料1つ
- 使い終わった canvas は幅と高さを1にしてから外す（freeCanvas）｜読んだ（ソース：bb/base/canvas.ts）｜https://github.com/bitbof/klecks/blob/main/src/app/script/bb/base/canvas.ts｜2026-12-01｜※iOS の canvas メモリ上限の対策と同じ形（3章）

### miniPaint（ソース公開）
- ソースは GitHub の viliusle/miniPaint で公開｜読んだ（ソース）｜https://github.com/viliusle/miniPaint｜2026-12-01｜資料1つ
- レイヤーを1枚の主 canvas へ描き直す作り。requestAnimationFrame で毎回回り、「描き直しが必要」の印（need_render）が立ったときだけ描く。拡大は zoomView という変換でかける｜読んだ（ソース：src/js/core/base-layers.js）｜https://github.com/viliusle/miniPaint/blob/master/src/js/core/base-layers.js｜2026-12-01｜資料1つ
- 筆圧は、0 や 0.5（筆圧なしの機器が返す値）のときは「筆圧なし」とみなす｜読んだ（ソース：src/js/tools/brush.js）｜https://github.com/viliusle/miniPaint/blob/master/src/js/tools/brush.js｜2026-12-01｜※0.5 の意味は MDN の pressure の説明と合う（2章）
- getCoalescedEvents は使っていない（ソース全体を検索して見つからず）｜読んだ（ソース）｜https://github.com/viliusle/miniPaint｜2026-12-01｜資料1つ

### Excalidraw（ソース公開）
- ソースは GitHub の excalidraw/excalidraw で公開｜読んだ（ソース）｜https://github.com/excalidraw/excalidraw｜2026-12-01｜資料1つ
- canvas を役割で3枚に分けて重ねる：動かない絵（StaticCanvas）・いま描いている線（NewElementCanvas）・選択枠など（InteractiveCanvas）。描いている線だけを別の canvas で描き直す｜読んだ（ソース：components/App.tsx、canvases/）｜https://github.com/excalidraw/excalidraw/tree/master/packages/excalidraw/components/canvases｜2026-12-01｜※MDN の「重ねた canvas」の勧めと同じ考え（3章）
- 画面の外にある物は描かない（isElementInViewport で見えている物だけ選ぶ）｜読んだ（ソース：scene/Renderer.ts）｜https://github.com/excalidraw/excalidraw/blob/master/packages/excalidraw/scene/Renderer.ts｜2026-12-01｜資料1つ
- 動かない絵の描き直しと pointermove の処理は、requestAnimationFrame で「1コマに1回」にまとめる（throttleRAF / withBatchedUpdatesThrottled）｜読んだ（ソース：renderer/staticScene.ts、reactUtils.ts、App.tsx）｜https://github.com/excalidraw/excalidraw/blob/master/packages/excalidraw/renderer/staticScene.ts｜2026-12-01｜資料1つ
- ペンを1回検出すると「ペンモード」になり、ペンモード中は手描きの道具で指（touch）の pointerdown を受け付けない｜読んだ（ソース：App.tsx の penDetected / penMode / allowOnPointerDown）｜https://github.com/excalidraw/excalidraw/blob/master/packages/excalidraw/components/App.tsx｜2026-12-01｜資料1つ
- canvas には CSS で touch-action: none を付けている｜読んだ（ソース：css/styles.scss）｜https://github.com/excalidraw/excalidraw/blob/master/packages/excalidraw/css/styles.scss｜2026-12-01｜資料1つ

### tldraw（ソース公開）
- ソースは GitHub の tldraw/tldraw で公開｜読んだ（ソース）｜https://github.com/tldraw/tldraw｜2026-12-01｜資料1つ
- **iOS では getCoalescedEvents を使わない**ようにしている。コメントに「iOS ではときどき getCoalescedEvents が無い」「iOS では使わない意図」とある｜読んだ（ソース：hooks/useCanvasEvents.ts の `!tlenv.isIos && ...`）｜https://github.com/tldraw/tldraw/blob/main/packages/editor/src/lib/hooks/useCanvasEvents.ts｜2026-12-01｜資料1つ｜確かめ不可（開けない）
- pointermove は画面全体（body）で受け、前回と同じ位置のイベントは捨てる｜読んだ（ソース：useCanvasEvents.ts）｜https://github.com/tldraw/tldraw/blob/main/packages/editor/src/lib/hooks/useCanvasEvents.ts｜2026-12-01｜資料1つ
- ペンモード中は、ペン以外の pointercancel（はじかれた手のひら）でペンの線を止めない｜読んだ（ソース：useCanvasEvents.ts のコメント）｜https://github.com/tldraw/tldraw/blob/main/packages/editor/src/lib/hooks/useCanvasEvents.ts｜2026-12-01｜資料1つ
- iPad で Apple Pencil をダブルタップすると小さな拡大窓が出るのを、ペンの touchstart/touchend を preventDefault して止めている｜読んだ（ソース：useFixSafariDoubleTapZoomPencilEvents.ts）｜https://github.com/tldraw/tldraw/blob/main/packages/editor/src/lib/hooks/useFixSafariDoubleTapZoomPencilEvents.ts｜2026-12-01｜資料1つ
- 画面に見えない図形を見分ける仕組み（notVisibleShapes）がある｜読んだ（ソース：editor/Editor.ts）｜https://github.com/tldraw/tldraw/blob/main/packages/editor/src/lib/editor/Editor.ts｜2026-12-01｜資料1つ
- tldraw の記事：iPad で Apple Pencil が画面に触れている間、指のイベントがブラウザへ届かなくなった（設定を変えても直らず）｜読んだ（文章）｜https://tldraw.dev/blog/a-touchy-subject｜2026-12-01｜資料1つ

### perfect-freehand（線の形を作る部品。ソース公開）
- ソースは GitHub の steveruizok/perfect-freehand で公開｜読んだ（ソース）｜https://github.com/steveruizok/perfect-freehand｜2026-12-01｜資料1つ
- 本物の筆圧を使うときは点に筆圧を入れ simulatePressure を false にする。入れなければ「点と点の間の距離」から筆圧をまねる｜読んだ（README）｜https://github.com/steveruizok/perfect-freehand#readme｜2026-12-01｜資料1つ
- 使い方の例：pointerdown で setPointerCapture、描く面に touchAction: 'none'、点は配列にためて全体から線の形を作り直す｜読んだ（README）｜https://github.com/steveruizok/perfect-freehand#readme｜2026-12-01｜資料1つ
- last を true にすると、線の終わりを最後の点ちょうどに描く（false だと少し手前）｜読んだ（README）｜https://github.com/steveruizok/perfect-freehand#readme｜2026-12-01｜資料1つ

## 2. ブラウザのペン入力の技術

- getCoalescedEvents：ブラウザが1つの pointermove にまとめた途中の点を全部取り出せる。速く描いたときの角ばりを防ぐ。HTTPS のときだけ使える｜読んだ（文章）｜https://developer.mozilla.org/en-US/docs/Web/API/PointerEvent/getCoalescedEvents ・ https://nutrient.io/blog/using-getcoalescedevents｜2026-12-01
- getCoalescedEvents は Safari・iOS Safari とも 18.2 から使える（18.1 まで無し）｜読んだ（対応表）｜https://caniuse.com/mdn-api_pointerevent_getcoalescedevents ・ https://bugs.webkit.org/show_bug.cgi?id=277185（iOS 版の実装、2024年7月に修正済み）｜2026-12-01｜確かめ済
- iOS Safari 18.2 の getCoalescedEvents は不完全で、中の点に pointerId と target が入っていない（Flutter が回避策を入れた）｜読んだ（文章）｜https://dart.googlesource.com/external/github.com/flutter/engine/+/23447c4674b0837ada66d29099147e05a695cec4 ・ https://github.com/flutter/engine/pull/56903｜2026-12-01｜※その後の版で直ったかは不明｜確かめ済
- getPredictedEvents：少し先の位置の「予想」の点。描いたように見せて遅れを小さく見せる用。予想なので外れることがあり、本当の点としてためてはいけない（例でもその場の1コマだけ描く）｜読んだ（文章）｜https://developer.mozilla.org/en-US/docs/Web/API/PointerEvent/getPredictedEvents｜2026-12-01｜資料1つ
- getPredictedEvents も Safari・iOS Safari 18.2 から使える｜読んだ（対応表）｜https://caniuse.com/mdn-api_pointerevent_getpredictedevents｜2026-12-01｜資料1つ
- pressure（筆圧）は 0〜1。筆圧の無い機器はボタンを押している間 0.5、それ以外は 0｜読んだ（文章）｜https://developer.mozilla.org/en-US/docs/Web/API/PointerEvent/pressure ・ miniPaint の brush.js（0.5 を「筆圧なし」とみなす）｜2026-12-01
- Apple Pencil の筆圧は「強く押さないと1にならない」「押し始めの値がいつも同じ」（Kleki のソースのコメント）｜読んだ（ソース）｜https://github.com/bitbof/klecks/blob/main/src/app/script/bb/input/pressure-normalizer.ts｜2026-12-01｜資料1つ
- touch-action：none＝ブラウザはスクロールも拡大もしない（自分の処理で受ける）。manipulation＝スクロールと2本指拡大はするがダブルタップ拡大はしない。ブラウザが自分でスクロールなどを始めると、ページには pointercancel が来る｜読んだ（文章）｜https://developer.mozilla.org/en-US/docs/Web/CSS/touch-action｜2026-12-01｜資料1つ
- touch-action は「触れ始めた時」に、触った物と親の値を重ねて決まる。触っている途中で値を変えても、その動作には効かない｜読んだ（文章）｜https://developer.mozilla.org/en-US/docs/Web/CSS/touch-action｜2026-12-01｜資料1つ
- iPad の Safari の pointermove は Apple Pencil で約240回/秒届く（低電力モードで約120回）。ただし画面の書き換えが遅れるとイベントが落ちる、という報告｜使う人（Apple 開発者フォーラム）｜https://developer.apple.com/forums/thread/689375｜2026-12-01｜資料1つ
- iPad の Safari で Apple Pencil Pro の pointermove で描くと、曲線が直線のつなぎ目のようになるという報告（返答なし）｜使う人（Apple 開発者フォーラム）｜https://developer.apple.com/forums/thread/776468｜2026-12-01｜資料1つ
- フォーラムで出た利用者側のこつ：Apple Pencil の「スクリブル」を切る（pointerdown が安定する）、Safari の「60fps付近を優先」を切る、低電力モードを切る｜使う人｜https://developer.apple.com/forums/thread/689375｜2026-12-01｜資料1つ
- getCoalescedEvents で集めた点は requestAnimationFrame でまとめて描き、指を離したら残りを描く、というやり方の勧め｜読んだ（解説ブログ）｜https://nutrient.io/blog/using-getcoalescedevents｜2026-12-01｜資料1つ｜確かめ済

## 3. 描画を軽くする技術

- 重ねた canvas：変わる頻度で canvas を分けて重ねる（いつも変わる物／たまに変わる物／変わらない物）｜読んだ（文章）｜https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Optimizing_canvas ・ Excalidraw のソース（3枚重ね）｜2026-12-01
- CSS の transform で拡大するのは GPU を使うので速い。ただし「大きい canvas を縮める」より「小さい canvas を広げる」か、拡大しないのが一番よい｜読んだ（文章）｜https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Optimizing_canvas｜2026-12-01｜資料1つ
- ほかの勧め：変わった所だけ描き直す、描く命令をまとめる、透明が要らないなら alpha:false、アニメーションは requestAnimationFrame｜読んだ（文章）｜https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Optimizing_canvas｜2026-12-01｜資料1つ
- 画面に見えている大きさの canvas 1枚に毎回描き直す作り（Kleki）・1枚の主 canvas に描き直す作り（miniPaint）・見えている物だけ描く作り（Excalidraw）｜読んだ（ソース）｜1章の各URL｜2026-12-01
- iOS Safari の canvas メモリの上限：全部の canvas の合計に上限があり（iOS 15 で約384MB、機種で違う）、超えると「Total canvas memory use exceeds the maximum limit」と出て、canvas が描けない・透明になる・getContext が null を返す｜読んだ（解説ブログ）・使う人（Apple 開発者フォーラム）｜https://www.pqina.nl/blog/total-canvas-memory-use-exceeds-the-maximum-limit/ ・ https://developer.apple.com/forums/thread/687866｜2026-12-01｜※数値の384MBは解説ブログのみ｜確かめ済
- canvas の大きさの計算：1画素4つの値（4バイト）。4096×4096 で約64MB｜読んだ（解説ブログ）｜https://www.pqina.nl/blog/total-canvas-memory-use-exceeds-the-maximum-limit/｜2026-12-01｜資料1つ｜確かめ済
- 対策：使い終わった canvas は幅と高さを1にして手放す（参照を外すだけでは Safari はメモリを返さないことがある）｜読んだ（解説ブログ）・読んだ（ソース：Kleki の freeCanvas）｜https://www.pqina.nl/blog/total-canvas-memory-use-exceeds-the-maximum-limit/ ・ https://github.com/bitbof/klecks/blob/main/src/app/script/bb/base/canvas.ts｜2026-12-01｜確かめ済
- OffscreenCanvas：DOM から切り離した canvas。worker（裏の処理）で描けるので、重い描画で画面の操作が止まりにくくなる。transferControlToOffscreen で画面の canvas を worker へ渡せる｜読んだ（文章）｜https://developer.mozilla.org/en-US/docs/Web/API/OffscreenCanvas｜2026-12-01｜資料1つ
- OffscreenCanvas は Safari・iOS Safari 16.2〜16.x で一部、17.0 から全部対応｜読んだ（対応表）｜https://caniuse.com/offscreencanvas｜2026-12-01｜資料1つ（2d の描き方が使えるかは表で区別されておらず不明）
- desynchronized：getContext('2d', {desynchronized:true}) で、ふつうの画面更新の流れを飛ばして描いた物を早く出す（遅れが小さくなる）。上に別の要素を重ねられない、画面がちらつく・裂ける場合がある、など注意あり｜読んだ（文章）｜https://developer.chrome.com/blog/desynchronized ・ https://developer.apple.com/forums/thread/689375（iPad での利用の勧め）｜2026-12-01
- desynchronized の 2D canvas は Safari 15・iOS Safari 15 から対応（対応表）｜読んだ（対応表）｜https://caniuse.com/wf-canvas-2d-desynchronized｜2026-12-01｜資料1つ（iPad で実際にどれだけ遅れが減るかは不明）
- content-visibility: auto：画面の外の要素の描画を飛ばす。contain-intrinsic-size で仮の大きさを決めておかないと高さが0になる。一度表示された後はその大きさを覚えるので、ページがずれにくい｜読んだ（文章）｜https://developer.mozilla.org/en-US/docs/Web/CSS/content-visibility｜2026-12-01｜資料1つ（Safari の対応版は表が読めず不明。web.dev の記事は読めなかった）
- iOS Safari で scrollTo の直後に getBoundingClientRect を呼ぶと、位置が正しくない値になることがある（スクロールの限界を超えた値を渡したとき。iOS 11 で確認）｜読んだ（解説ブログ）｜https://muffinman.io/blog/ios-safari-get-bounding-client-rect-bug｜2026-12-01｜資料1つ（今の iOS で起きるかは不明）

## 4. 漫画工房で起きていそうな原因（すべて推測。/home/claude/tateyomi/index.html を読んで考えたもの。iPad で確かめていない）

- 推測①：全ページの絵の canvas を全部、同時に画面に並べている。ページごとにレイヤー canvas（1000×1413画素＝約5.6MB/枚）・コマ枠 canvas・吹き出し canvas があり、ページ数×レイヤー数ぶん増える。拡大は各ページへ CSS の transform: scale をかけるだけ（applyZoom）。公開アプリ（Kleki・miniPaint）は「画面の大きさの canvas 1枚に描き直す」か、Excalidraw のように「見えている物だけ描く」ので、ここが大きく違う。スクロールのたびに大きな canvas を何枚も合成するので、ページ移動のかくつきの原因になりやすい｜推測｜index.html の newRaster・buildPages・applyZoom（883〜1035行あたり）｜2026-12-01
- 推測②：iOS の canvas メモリ上限（約384MB）に近づいている可能性。取り消し用に、線を引くたびにレイヤー全体の写し（約5.6MB）を作り、最大30回分ためる（HMAX=30、pushRaster の copyCanvas）＝それだけで約170MB。あふれた古い写しは捨てるだけで幅・高さを1にしていない。保存（4秒ごと）や塗りつぶし・スポイトのたびに renderPage で新しい canvas を作り、これも手放していない。上限を超えると描けない・透明になるので、重さや不具合の元になりうる｜推測｜index.html の pushH・pushRaster・renderPage・saveWork（695〜733行・1227〜1232行あたり）｜2026-12-01
- 推測③（ペンが飛ぶ）：点の位置は、イベントのたびに p._box.getBoundingClientRect()（ページの今の位置）から計算している（toLocal）。描いている途中で #desk のスクロール位置が変わると（慣性スクロールの残り・「ペンだけで描く」中の指スクロール・ページを選び直したときの scrollIntoView・keepSelVisible の自動スクロールなど）、同じペン位置でもページ上の位置が急に変わり、線が飛んだように見える。Kleki は自前の慣性スクロールで、描いている間の表示の動きを自分で管理している｜推測｜index.html の toLocal（1107行）・pointermove（1178〜1184行）｜2026-12-01
- 推測④（ペンが飛ぶ）：iOS で getCoalescedEvents をそのまま使っている。iOS 18.2 の実装は不完全という報告があり、tldraw は iOS では使わないようにしている。中の点の位置がおかしい場合、それがそのまま線になる｜推測｜index.html 1183行、tldraw の useCanvasEvents.ts、Flutter の回避策｜2026-12-01
- 推測⑤（ペンが飛ぶ）：pointermove を window 全体で受け、ペンの線はページの pointerdown で始める。ペンが別のページの上で pointerdown すると setCurPage で全ページのクラスを付け替え、場合によって applyZoom（全ページの大きさを書き換え）が走る。この重い処理の間にイベントが落ちると（フォーラムの「画面の書き換えが遅いと落ちる」報告）、点と点の間が長い直線でつながり、飛んだように見える｜推測｜index.html の setCurPage（1000行）・applyZoom（1025行）｜2026-12-01
- 推測⑥（かくつき）：線の描き途中は、ページと同じ大きさの live canvas（約5.6MB）を毎回その場で描き、線の終わりに drawImage でレイヤーへ重ねる。描き途中の canvas 自体は重ねた canvas の考え方に合っているが、どの大きさでも毎回ページ全体の大きさなので、拡大中（最大12倍）は大きな面を合成することになる｜推測｜index.html の startStroke・endStroke（1127〜1170行）｜2026-12-01
- 推測⑦（かくつき）：2本指の拡大・回転（touchmove）のたびに applyZoom が全ページの style を書き換え、querySelectorAll も走る。requestAnimationFrame でまとめていない（Excalidraw・Kleki・miniPaint はまとめている）｜推測｜index.html 1071〜1080行・applyZoom｜2026-12-01
- 推測⑧：Apple Pencil の筆圧は「押し始めの値が同じ」「強く押さないと1にならない」問題があり、そのまま使うと書き始めの太さが不自然になる可能性（Kleki は補正している）。今の作りは e.pressure をそのまま使う（widthFor）｜推測｜index.html 1124行｜2026-12-01

### 4章の推測を1つずつ確かめた結果（2026-12-01 作る回・v32〜v33）
- 推測①：コードで確かめた（全ページの canvas が並ぶ）。→ v32「1ページ集中」で、ほかのページを display:none にして描かないようにした。実機でのかくつきの差はまだ確かめていない（確認部屋⑦）
- 推測②：コードで確かめた（取り消しの写しを捨てるだけ・使い捨て canvas も手放していない）。→ v32 取り消しの写しを幅高さ1にして手放す（freeEntry）、v33 保存の見本・スポイト・塗りつぶし・書き出し・スマホで読む の使い捨て canvas も手放す（freeC）。iPadのメモリ量は計っていない
- 推測③：コードで確かめた（描いている間も #desk はスクロールできる）。→ v32（試し中）描いている間は #desk の overflow を hidden にしてスクロールと惰性を止め、終わったら戻す（holdDesk）。iOS で overflow を変えたときにスクロール位置がずれないかは実機で確認（確認部屋⑧）
- 推測④：iOS の中の点がおかしいかはこちらで再現できない。→ v32 中の点が数字でない・前の点から大きく離れるときは使わない、という確かめを足した（tldraw のように iOS で全部止めるのは、速い線が角ばるので見送り）
- 推測⑤：未対応（1ページ集中ではほかのページに触れないので起きにくい）
- 推測⑥：未対応（描き途中の canvas をページの大きさのままにしている。拡大中の重さは実機で見てから）
- 推測⑦：コードで確かめた（touchmove ごとに applyZoom）。→ v33 requestAnimationFrame で画面の書き換え1回に1度だけにした
- 推測⑧：未対応（筆圧の補正）

## 5. 読めなかった資料
- web.dev の content-visibility の記事（https://web.dev/articles/content-visibility）：読み込みの許可が時間切れで読めず。MDN で代わりに確かめた｜2026-12-01
- MDN の touch-action・content-visibility・OffscreenCanvas の対応表（ブラウザごとの版）：ページの表の部分が取れず不明｜2026-12-01
- iOS Safari 18.2 の getCoalescedEvents の不具合（pointerId なし）が、その後の版で直ったか：資料が見つからず不明｜2026-12-01
- tldraw が iOS で getCoalescedEvents を止めた具体的な理由（どんな症状か）：ソースのコメント以上は見つからず不明｜2026-12-01
- 今の iPadOS の canvas メモリ上限の正確な値：iOS 15 の約384MB 以外は不明｜2026-12-01
- 漫画工房の実機（iPad）での計測：していない（推測の確かめはまだ）｜2026-12-01
