# Agent Reach — установка и настройка

Скилл — это только маршрутизатор: он говорит агенту, каким upstream-инструментом
читать ту или иную платформу. Сами инструменты ставит CLI `agent-reach`,
поэтому на каждой новой машине нужно один раз выполнить установку.

Источник: https://github.com/Panniantong/agent-reach (MIT), файлы скилла
скопированы из `agent_reach/skill/` коммита `93ae1d1` (v1.5.0).

## 1. Поставить CLI

```bash
pipx install https://github.com/Panniantong/agent-reach/archive/main.zip
# или, если pipx нет / Python из Homebrew (PEP 668):
python3 -m venv ~/.agent-reach-venv
source ~/.agent-reach-venv/bin/activate
pip install https://github.com/Panniantong/agent-reach/archive/main.zip
```

## 2. Проверить и доустановить зависимости

```bash
agent-reach install --env=auto            # только проверка, ничего не меняет
agent-reach install --env=auto --dry-run  # что сделает --system
agent-reach install --env=auto --system   # реально ставит gh CLI, mcporter, настраивает yt-dlp + Exa
```

Базовые каналы после этого работают без ключей: веб-страницы (Jina Reader),
YouTube, GitHub, RSS, Exa-поиск, V2EX.

## 3. Опциональные каналы (по желанию)

```bash
agent-reach install --env=auto --system --channels=twitter,reddit,bilibili
agent-reach install --env=auto --system --channels=all
```

Имена каналов: `opencli`, `twitter`, `xiaoyuzhou`, `xueqiu`, `xiaohongshu`,
`reddit`, `facebook`, `instagram`, `bilibili`, `linkedin`, `all`.

Что требует данных от пользователя:

| Канал | Что нужно | Команда |
|-------|-----------|---------|
| Twitter/X | cookies через Cookie-Editor | `agent-reach configure twitter-cookies` |
| Reddit | вход в аккаунт (OpenCLI или `rdt login`) | см. docs/install.md upstream |
| Facebook / Instagram | расширение OpenCLI в Chrome + вход | `--channels=facebook,instagram` |
| 小红书 (XHS) | сессия Chrome через OpenCLI или cookies | `agent-reach configure xhs-cookies` |
| 雪球 (Xueqiu) | cookies из Chrome | `agent-reach configure --from-browser chrome --platform xueqiu` |
| 小宇宙 (подкасты) | бесплатный Groq API key | `agent-reach configure groq-key` |
| LinkedIn | вход через `uvx mcp-server-linkedin --login` | `mcporter config add linkedin ...` |

Совет по безопасности: для платформ с cookie-авторизацией используйте
отдельный (не основной) аккаунт — cookies дают полный доступ к аккаунту,
а платформы могут банить за не-браузерные запросы.

## 4. Проверка

```bash
agent-reach doctor            # человекочитаемый статус каналов
agent-reach doctor --json     # active_backend для каждой платформы — на это опирается скилл
agent-reach check-update      # проверка новой версии
```

## Ограничения окружения

В песочнице Claude Code on the web исходящий трафик проходит через egress-прокси
организации, который пропускает только разрешённые хосты. Поэтому там
`youtube.com`, `r.jina.ai`, `v2ex.com`, `api.bilibili.com`, `mcp.exa.ai` и т.п.
отдают 403 на CONNECT, и каналы не отвечают, даже когда установлены корректно.
Полноценно скилл работает на локальной машине пользователя.
