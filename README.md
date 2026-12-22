# Orbit · 环形音乐序列器

**[▶ 开始编曲 · Play Orbit ↗](https://zkx835.github.io/orbit-sequencer/)**

按播放键，点击圆环上的点修改音符，然后导出 WAV。

Press Play, toggle notes on the rings and export a WAV loop.

Draw a four-track loop on a rotating record and export it as a WAV file.

让节奏看得见。四条圆环共用一根指针，点一下就能听到这一步在下一圈怎样改变旋律。右侧的直线轨道与圆环同步。

![Orbit · 环形音乐序列器 · local preview](docs/preview.png)

## 本地运行 / Run locally

Modern browser · Web Audio · standalone HTML · optional Python 3

```sh
python -m http.server 8080 --bind 127.0.0.1
```

双击 index.html 或访问 http://127.0.0.1:8080。按空格播放，点圆环改音符，尝试 Remix 和 Undo。

Open index.html directly or visit http://127.0.0.1:8080. Press Space, toggle a note, try Remix and Undo, then export.

## How it works

Each revolution covers 16 steps over eight beats. The visual playhead follows the audio clock. A separate render path writes four turns to WAV, respecting muted tracks.

## 验证范围 / Verification

已验证播放界面与 WAV 导出，检查到非空采样。

The playback view and WAV export were exercised in Chrome. The output contained nonzero samples.

## 已知限制与下一步 / Limits and next steps

固定四轨和十六步。下一步加入工程保存与键盘编辑。

The grid is fixed at four tracks and 16 steps. Next, add project saves and keyboard editing.

## 开发与来源 / Development and credits

本项目采用 AI 辅助开发。截图或视频帧来自本地运行，展示数据仅用于演示。

AI coding tools assisted development. The preview comes from a local run with demo content.

The standalone page uses no external package manager.
