# GitHub Copilot デモ

## 概要
1. 簡単な例 FizzBuzz, うるう年判定
2. 実際の業務するときや本格的なコードを書くとき 電卓アプリ
3. テストコード 電卓アプリのテスト
4. GitHub Actions, ドキュメント
5. GitHub Copilotの有効化手順 Enterprise, Organization, ユーザへの割り当て

***

WSL, Codespaces, VS Code等を事前に立ち上げておく。  
電卓アプリでCodespacesを使う場合は、
「Codespasesでデモを行いたいが、立ち上げに少し時間を要するので、まずは簡単な例を、ローカル環境、NeoVimでお見せする」

## 簡単な例 FizzBuzz
NeoVimで行う場合、`:Copilot config`を入力する必要がある場合がある。  
そのほかコマンド: `:Copilot enable`, `:Copilot status`  
VPNは切っておくこと！Copilotの通信をはじいてしまうことがある。特に、WSL経由だと。

### FizzBuzz.py
`nvim fizzbuzz.py`
* FizzBuzzを打つだけでもコード提案してくれる。
* 詳しくコメントするには、
```
# 3の倍数のとき、Fizzと表示
# 5の倍数のとき、Buzzと表示
# 3の倍数かつ5の倍数のとき、FizzBuzzと表示
# それ以外のとき、数字を表示
# 1から20までの数字を出力する
```

```
def fizzbuzz(n):
    if n % 3 == 0 and n % 5 == 0:
        return 'FizzBuzz'
    elif n % 3 == 0:
        return 'Fizz'
    elif n % 5 == 0:
        return 'Buzz'
    else:
        return n

if __name__ == '__main__':
    for i in range(1, 101):
        print(fizzbuzz(i))
```

### うるう年判定
*  if文で書く場合
```
def is_leap_year(year):
    if year % 4 == 0 and year % 100 != 0 or year % 400 == 0:
        return True
    else:
        return False
```

*  calendarモジュールを使う場合 (Pythonなら、If文で書かなくてもモジュールありそうじゃない？Calendarと入力してみよう)
```
from calendar import isleap

year = int(input("西暦を入力してください: "))
if isleap(year):
    print(year, "年はうるう年です")
else:
    print(year, "年はうるう年ではありません")
```

***


## 実際の業務するときや本格的なコードを書くとき 電卓アプリ
`npm run serve-web`
Codespacesでのデモを推奨
### 四則演算以外の機能を追加しよう。四則演算以外は、何かモジュールを使う必要があるな。
`src/common/stores/CalculatorStore.js:207`

```
      case 'modulo':
          if(_numbersFromBuffer[1] === 0) {
            calculation = 'Error';
          } else {
            calculation = _numbersFromBuffer[0] % _numbersFromBuffer[1];
          }
          _symbolKeyTyped = '%';
          break;
        case 'power':
          calculation = Math.pow(_numbersFromBuffer[0], _numbersFromBuffer[1]);
          _symbolKeyTyped = '^';
          break;
```
似た感じで書いてくれるし、0割りはErrorがでるようにしてくれる。
そのほか、`power`, `sin`, `cos`, `tan`, `root`


### ボタンの追加
ここはCopilotがうまく提案してくれないこともある。そこは言語ごとの得意不得意やコード内に書かれている情報とかに依存する。

`src/common/components/KeyboardRender.js:37`
```
      <div className='keyboard-row'>
        <Key keyType='operator' keyValue='moduro' keySymbol='%' />
        <Key keyType='operator' keyValue='power' keySymbol='^' />
        <Key keyType='operator' keyValue='root' keySymbol='√' />
      </div>
```

`src/styles/main.css:107`
```
.operator.moduro {
  background-color: #68cef1;
  padding-left: 13px;
  padding-right: 13px;
}
.operator.power {
  background-color: #68cef1;
  padding-left: 13px;
  padding-right: 13px;
}
.operator.root {
  background-color: #68cef1;
  padding-left: 13px;
  padding-right: 13px;
}
```

### ビルド
    * `npm run build`
    * `npm run serve-web`


## テストコード 電卓アプリのテスト
`src/_tests_/spec/stores/CalculatorStore-test.js:505`
* moduroのテストコード
```
  it('handles decimal divide calculations (10%4=2, %2=0)', function() {
    expect(CalculatorStore.getDisplayScreen()).toEqual('0');
    callback(actionKeyTyped('number', '1'));
    callback(actionKeyTyped('number', '0'));
    callback(actionKeyTyped('operator', 'moduro'));
    expect(CalculatorStore.getDisplayScreen()).toEqual('10');
    callback(actionKeyTyped('number', '4'));
    expect(CalculatorStore.getDisplayScreen()).toEqual('4');
    callback(actionKeyTyped('action', 'equal'));
    expect(CalculatorStore.getDisplayScreen()).toEqual('2');
    expect(CalculatorStore.getDisplayFormulae()).toEqual([
      { id: undefined, literal: '10 % 4', operator: 'moduro' }]);
    resetTyping();
  });
```

* 生成したテストの説明
```
スクリーンに最初0があるか
10を入力する。moduroを選択する。4を入力する。=をクリックすると、計算結果が2となるか。
```

* 実際にテストする
`npm test`


***

## GitHub Actions, ドキュメント

## GitHub Copilotの有効化手順 Enterprise, Organization, ユーザへの割り当て