# 2026年最新版 WSL2だけで Docker Compose 環境構築手順（Windows10/11対応）

**Docker Desktop不要**で、WSL 上に Docker Engine + Compose を入れる方法です。
（Windows 10 / 11 対応）

---

## ① WSL2 インストール（まだなら）

PowerShell（管理者）で：

```powershell
wsl --install
```

再起動後、Ubuntu を入れる。

確認：

```powershell
wsl -l -v
```

`VERSION 2` ならOK。

---

## ② Ubuntu起動して更新

```bash
sudo apt update && sudo apt upgrade -y
```

---

## ③ systemd 有効化（重要）
※すでに対応されている場合は不要

```bash
sudo nano /etc/wsl.conf
```

追記：

```ini
[boot]
systemd=true
```

保存後、Windows側PowerShellで：

```powershell
wsl --shutdown
```

再度Ubuntu起動。

確認：

```bash
systemctl is-system-running
```

---

## ④ Docker Engine インストール（公式推奨）

```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | \
sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

インストール：

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

---

## ⑤ Docker起動

```bash
sudo systemctl start docker
sudo systemctl enable docker
```

確認：

```bash
sudo systemctl status docker
```

---

## ⑥ sudoなしでdocker使う（推奨）

```bash
sudo usermod -aG docker $USER
```

反映：

```bash
exit
```

もう一度Ubuntu起動。

---

## ⑦ 動作確認

```bash
docker version
docker compose version
docker run hello-world
```

---

## ⑧ Compose テスト

```bash
mkdir testapp && cd testapp
nano compose.yaml
```

### 内容

```yaml
services:
  web:
    image: nginx
    ports:
      - "8080:80"
```

### 起動

```bash
docker compose up -d
```

Windowsブラウザで：

```text
http://localhost:8080
```

### 停止  
※コンテナが削除されるがvolumeにデータは保持されるため問題なし

```bash
docker compose down
```

### volumeごと完全削除
```bash
docker compose down -v
```