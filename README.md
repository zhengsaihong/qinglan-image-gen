# Qinglan Image Gen for Codex

Generate or edit images with `gpt-image-2` from Codex. The skill sends requests to `https://new.api.qinglanrelay.xyz/v1` and saves each result locally.

## Install

Clone this repository into Codex's skills directory, retaining the `terln-image-gen` folder name:

```bash
git clone https://github.com/zhengsaihong/qinglan-image-gen.git ~/.codex/skills/terln-image-gen
```

Start a new Codex turn after installation, then request an image or invoke `$terln-image-gen` explicitly.

## Installation complete: how to use it

Open a new Codex conversation so it can discover the installed skill. Then use either ordinary language or explicitly invoke the skill:

```text
使用 $terln-image-gen 生成一张飞牛在云海中飞翔的梦幻插画。
```

More examples:

```text
用 $terln-image-gen 生成一张极简风格的咖啡店海报，不要文字。
```

```text
用 $terln-image-gen 把我附上的产品图背景改成纯白色，保留产品不变。
```

Codex will save the generated image locally and return its saved path. For edits, attach the image in the conversation and state clearly what must stay unchanged.

## Required local configuration

Each user must configure their own gateway credential in `~/.codex/config.toml`. The provider table may have any name, but the gateway URL and token must be in the same table:

```toml
[model_providers.custom]
base_url = "https://new.api.qinglanrelay.xyz/v1"
experimental_bearer_token = "YOUR_OWN_TOKEN"
```

Do not commit `config.toml` or any credential to this repository.
