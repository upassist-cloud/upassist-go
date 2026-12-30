# Правила репозитория `upassist-cloud/upassist-go`

Официальный публичный Go SDK и CLI для Upassist (Go 1.24, `oapi-codegen`).

## Важно

- Репозиторий **публичный** — никаких внутренних токенов, секретов и приватных URL.
- `client.gen.go` генерируется из `upassist-cloud/sdks` — не редактировать сгенерированный код вручную.
- Перед коммитом и PR обязательно прогонять:
  ```bash
  go vet ./... && go test ./...
  ```

## Скиллы и хуки

- `.agents/skills/upassist-git-pr/SKILL.md`, `upassist-review-checklist`.
- `.claude/hooks/pre-tool-guard.sh`.
