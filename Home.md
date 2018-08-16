# NFC Type-A Mifare Ultralight + WebUSB カードリーダーの開発

WebUSB は libusb のラッパーなため、WebUSB で NFCカードリーダーに接続する場合は以下の知識が別途必要になる

- libusb API の知識
- USBプロトコルの知識
- NFCの知識
- Mifare の知識
- Mifare Ultralight の知識
- NFCとUSBのプロトコルの知識

# Start

まずはじめに、WebUSB の概要から学ぶ

https://developers.google.com/web/updates/2016/03/access-usb-devices-on-the-web

この記事には、WebUSBの概要と、簡単なサンプルコードが書いてある。

この記事や周辺情報を読み解くと以下の事がわかる

- WebUSB は Chrome 61+ で利用できる。他のブラウザではまだ利用できない(2018/08)
  - [can i use WebUSB](https://caniuse.com/#search=WebUSB)
- WebUSB を使用するには、onclickなどのユーザイベントを起点とする必要がある
- ダイアログが表示されるので、ユーザがそれを操作しないとUSBデバイスとブラウザは会話できない
- navigator.usb.requestDevice で接続するUSBデバイスのベンダーIDを指定する必要がある

SONY RC-S380 と接続する場合は、以下のように `vendorId: 0x054c` を指定する。
`0x054c` は SONY を表している。

```js
const usb = await navigator.usb.requestDevice({ filters: [{ vendorId: 0x054c }] });
```


# Mifare 
Mifare は Felica とは違うが NFC の一種だ。 NFC Type-A と呼ばれる。Falica は NFC-Type F になる。
NFCはISOで規格化されている(TODO: どのISOかあとで書き足す)

# Mifare Ultralight

Mifare Ultralight(以下ULと略す) は、7byteのUID(ユーザが書き換え不能,ユニーク)と、一度だけ書き込み可能な4byteと、自由に書き込み可能な48byteの領域をもった最もシンプルなMifare規格のカードになる。ULは認証機能を持たない。

ULのメモリマップは以下のようになっている

```
PAGE |
0x00 | SN0    SN1    SN2    BCC0   -> SN{n}がシリアルナンバー, BCC{n}がチェックサム
0x01 | SN3    SN4    SN5    SN6
0x02 | BCC1   INTER  LOCK0  LOCK1  -> INTER は Internal
0x03 | OTP0   OTP1   OTP2   OTP3   -> OTPはOne time programing領域
0x04 | DATA0  DATA1  DATA2  DATA3  -> DATA{n} が自由書き換え領域
0x05 | DATA4  DATA5  DATA6  DATA7
0x06 | DATA8  DATA9  DATA10 DATA11
0x07 | DATA12 DATA13 DATA14 DATA15
0x08 | DATA16 DATA17 DATA18 DATA19
0x09 | DATA20 DATA21 DATA22 DATA23
0x0A | DATA24 DATA25 DATA26 DATA27
0x0B | DATA28 DATA29 DATA30 DATA31
0x0C | DATA32 DATA33 DATA34 DATA35
0x0D | DATA36 DATA37 DATA38 DATA39
0x0E | DATA40 DATA41 DATA42 DATA43
0x0F | DATA44 DATA45 DATA46 DATA47
```



