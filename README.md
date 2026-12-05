# TypeTorch Claude Code plugins

A [Claude Code](https://claude.com/claude-code) plugin marketplace for [TypeTorch](https://github.com/typetorch):
hot-swap deploys for roblox-ts Roblox games.

## Install

In Claude Code:

```text
/plugin marketplace add typetorch/claude-plugin
/plugin install typetorch@typetorch
```

From a shell instead:

```sh
claude plugin marketplace add typetorch/claude-plugin
claude plugin install typetorch@typetorch
```

From a local checkout: `claude plugin marketplace add ./claude-plugin`.

`typetorch init` (the CLI's guided setup) adds this marketplace by itself when it offers to start Claude Code at the
end.

## Plugins

| Plugin | Contents |
|---|---|
| `typetorch` | the **typetorch-migrate** skill: migrates a roblox-ts game to TypeTorch, or sets up a new one from the template; **typetorch-ui-check** and **typetorch-post-deploy**: what players' screens showed (frames drawn from recorded sessions), the UI lint, and the check after a deploy, through the game backend's MCP server |

Use it by asking "migrate this project to typetorch" (or "set up typetorch"), or run `/typetorch:typetorch-migrate`.
The skill does every local step (detect, plan, migrate, build, check the payload) and never touches API keys, signing
keys, Roblox or deploys. It ends with a numbered "What you need to do" list.

### The backend's MCP server

The plugin adds an MCP server, `typetorch-backend`: the game backend's `POST /v1/mcp` (backend README "Replays for
agents"). Its tools only read, with the key's permissions: recorded sessions (`render_frame` and `contact_sheet` return
images of what the player's screen showed, `ui_lint`, `ui_lint_recent`, `ui_lint_diff`, `last_screens`,
`replay_summary`), deploys (`build_report`, `deploys`), the game (`error_logs`, `live_servers`, `alerts`,
`experiments`) and the analytics queries (`run_query`). Set two environment variables before starting Claude Code:

```sh
export TYPETORCH_BACKEND_URL=https://backend.example.com   # no trailing slash
export TYPETORCH_MCP_TOKEN=ttk_...                          # a key in the viewer group (read-only)
```

The MCP token is a backend key in a read group, never the admin token (`TYPETORCH_ADMIN_TOKEN`). Make one from the game
folder (a newer CLI; on CLI 0.19 use `keys create --name claude-mcp --role analyst`):

```sh
bun run typetorch apikeys create --name claude-mcp --group viewer --expires 90d
```

| Group | Gives the agent |
|---|---|
| `viewer` | every MCP tool: the explorer's data, the queries and SQL, read-only |
| `analyst` | the same, plus turning a pid into a Roblox UserId (`/v1/identity/resolve`) |

The key is shown once: put it straight into your shell's secret store or environment, never in a file in the repo or
in chat. Revoke it with `typetorch apikeys revoke <id>` (or on the backend's Settings page, Access, Keys). Groups and
permissions: [Keys, groups and members](https://github.com/typetorch/docs/blob/main/guides/backend-operations.md#keys-groups-and-members).

Without them the server points at `http://127.0.0.1:8787` (`bun run local` in the backend) and shows as failed when
nothing runs there; the migrate skill doesn't need it. Ask "check the UI on phones" or "check the deploy", or run
`/typetorch:typetorch-ui-check` / `/typetorch:typetorch-post-deploy`.

The migrate skill is a copy of `agents/skills/typetorch-migrate/SKILL.md` in [typetorch/docs](https://github.com/typetorch/docs);
the full playbook is [agents/AGENTS.md](https://github.com/typetorch/docs/blob/main/agents/AGENTS.md) there. Keep both
copies in sync.

## Layout

```text
.claude-plugin/marketplace.json                     the marketplace (name: typetorch)
plugins/typetorch/.claude-plugin/plugin.json        the plugin manifest
plugins/typetorch/.mcp.json                         the backend's MCP server (TYPETORCH_BACKEND_URL, TYPETORCH_MCP_TOKEN)
plugins/typetorch/skills/typetorch-migrate/SKILL.md the migrate skill
plugins/typetorch/skills/typetorch-ui-check/        the UI check (recorded frames, the UI lint)
plugins/typetorch/skills/typetorch-post-deploy/     the check after a deploy
```

Check changes with `claude plugin validate .` and `claude plugin validate ./plugins/typetorch`.

## The TypeTorch MCP server

Not part of this plugin: the TypeTorch CLI is an MCP server itself (`typetorch mcp`, CLI 0.11+). It lets an agent run
the Studio loop (`typetorch serve`) and drive the attached Studio. Add it from the game repo:

```sh
claude mcp add typetorch -- bunx typetorch mcp
```

Tools: `serve_status`, `serve_start`, `serve_stop`, `serve_logs`, `studio_logs`, `studio_reconnect`, `studio_play`,
`studio_stop`.

**Planned:** more skills (framework, deploy, assets, the UI kit) and a Claude Code mod (deploy pane, status line,
`/tt` commands, toasts).

## License

MIT
