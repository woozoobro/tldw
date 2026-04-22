# tldw

PEP 723 single-file CLI. `uv`가 deps 알아서 관리.

세 개의 서브커맨드:

- **`tldw dl URL`** — YouTube 영상/오디오 다운로드
- **`tldw text URL`** — 자막 or STT로 평문 텍스트만 뽑아 stdout (Claude 안 태움)
- **`tldw sum URL`** — 텍스트 뽑은 뒤 Claude Code CLI(`claude -p`)로 요약까지

## 설치

```bash
brew install uv ffmpeg

# 이 저장소 내에서
chmod +x tldw
mkdir -p ~/.local/bin
ln -sf "$(pwd)/tldw" ~/.local/bin/tldw
```

`~/.local/bin`이 PATH에 없으면 셸 rc에 추가:

```bash
# ~/.zshrc 또는 ~/.bashrc
export PATH="$HOME/.local/bin:$PATH"
```

- macOS + Apple Silicon 권장 (mlx-whisper 때문). 비Mac에서 STT 쓰려면 `tldw` 상단 `dependencies = [...]` 블록을 `faster-whisper` 로 교체.
- 첫 실행은 `uv`가 deps 받느라 몇 초~몇십 초.
- Whisper 모델(`large-v3-turbo`, ~1.5GB)은 첫 STT 실행 시 HuggingFace에서 자동 다운, `~/.cache/huggingface/hub/`에 캐시.

## 사용법

```bash
# 다운로드 — 영상 mp4 (기본), ~/Downloads/yt/*.mp4
tldw dl https://youtu.be/XXXX

# 다운로드 — 오디오만 (m4a)
tldw dl https://youtu.be/XXXX --audio

# 다운로드 — 다른 폴더, Firefox 쿠키
tldw dl https://youtu.be/XXXX --out ~/podcasts --cookies firefox

# 텍스트만 뽑기 (요약 프롬프트 직접 쓰고 싶을 때)
tldw text https://youtu.be/XXXX > /tmp/t.md
# 그리고 Claude Code 세션에서: @/tmp/t.md 이 영상의 논쟁 포인트만 정리해줘

# 파이프
tldw text https://youtu.be/XXXX | pbcopy
tldw text https://youtu.be/XXXX | wc -w

# 요약 (기본 프롬프트)
tldw sum https://youtu.be/XXXX

# 요약 (커스텀 프롬프트)
tldw sum https://youtu.be/XXXX --prompt "영어로 한 문단 요약"

# 영어 영상
tldw text https://youtu.be/XXXX --lang en

# 자막 무시하고 Whisper 강제
tldw sum https://youtu.be/XXXX --force-stt
```

## 트러블슈팅

**`HTTP Error 403` / `Sign in to confirm you're not a bot`** — `--cookies firefox` (또는 chrome/safari) 추가. Firefox가 가장 호환성 좋음 (쿠키 암호화 안 함). 서드파티 "Get cookies.txt" 확장은 과거 맬웨어 사례 있어 절대 쓰지 말 것.

**자막이 있는데 STT로 빠짐** — 언어 태그 변형 시도: `--lang ko-KR` 등. 실제 태그 확인: `yt-dlp --list-subs URL`.

**SABR / `only images available`** — `uv cache clean` 후 재실행해서 yt-dlp 최신 받기. 그래도 안 되면 `bgutil-ytdlp-pot-provider` 별도 설치.

**`claude` 명령 못 찾음 (`tldw sum`)** — Claude Code CLI가 PATH에 없음. `tldw text` 로 뽑아서 Claude Code 세션에 직접 붙이는 루트 사용.

## 동작 원리 (PEP 723)

`tldw` 파일 상단의 `# /// script ... # ///` 블록에 파이썬 버전과 의존성이 선언돼 있음. shebang(`#!/usr/bin/env -S uv run --script`)이 그 메타데이터를 읽어 격리된 venv를 자동 구성하고 실행. `requirements.txt` / `pyproject.toml` / `pip install` 전부 없음.
