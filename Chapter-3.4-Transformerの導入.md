環境設定の手順（macOS / Apple Silicon 対応）

本プロジェクトは Apple Silicon（arm64）Mac 上で
PyTorch 2.7 + MPS（GPU） を利用する構成を前提としています。

1. 前提条件

macOS（Apple Silicon：M1 / M2 / M3）

Python 3.10 または 3.11（arm64）

Homebrew が /opt/homebrew にインストールされていること

確認コマンド：

uname -m


出力が arm64 であることを確認してください。

2. Python 仮想環境の作成
2.1 arm64 Python を使って venv を作成
cd transformer_text_gen

python3 -m venv venv
source venv/bin/activate


※ /opt/homebrew/bin/python3 が使われるのが望ましいです。

2.2 pip の更新
python -m pip install -U pip setuptools wheel

3. 依存ライブラリのインストール（torch 以外）

requirements.txt は以下の内容になっていることを確認してください：

requests==2.32.3
numpy==2.2.5
janome==0.5.0


インストール：

python -m pip install -r requirements.txt

4. PyTorch のインストール（公式 wheel 使用）

macOS（Apple Silicon）では、PyTorch は 公式 wheel index を指定してインストールします。

python -m pip install torch==2.7.0 torchvision torchaudio \
  --index-url https://download.pytorch.org/whl/cpu


※ MPS（Apple GPU）は CPU wheel でも利用可能です。

5. 動作確認

以下を実行し、すべて問題なく表示されれば導入完了です。

python -c "
import platform, torch, numpy
print('arch:', platform.machine())
print('torch:', torch.__version__)
print('mps:', torch.backends.mps.is_available())
print('numpy:', numpy.__version__)
"


期待される出力例：

arch: arm64
torch: 2.7.0
mps: True
numpy: 2.2.5

6. 依存関係チェック（任意）
python -m pip check

No broken requirements found.


と表示されれば問題ありません。

7. コード側での MPS 利用例
import torch

device = "mps" if torch.backends.mps.is_available() else "cpu"
print("using device:", device)

注意事項（重要）

Rosetta（x86_64）版 Python を使わないこと

numpy ... x86_64.whl が出た場合は環境を作り直してください

requirements.txt に torch を書かないこと（環境依存トラブル防止）

PyTorch のバージョン変更時は公式サイトの対応状況を確認してください

参考

PyTorch official install guide
[https://pytorch.org/get-started/locally/](https://pytorch.org/get-started/locally/?utm_source=chatgpt.com)
