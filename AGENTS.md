# ThinkTime repository rules

ThinkTime ships two Claude Code plugins, `think-time` and `lateral`, through this repository's marketplace. `think-time` depends on `lateral`.

- The repository root contains the single `.claude-plugin/marketplace.json`.
- `ThinkTime/.claude-plugin/plugin.json` and `Lateral/.claude-plugin/plugin.json` are the only plugin manifests. Plugins are siblings, never nested.
- `think-time` lists `lateral` in its `dependencies` array; keep it there.
- Keep each marketplace entry name and plugin manifest name aligned: `think-time` and `lateral`. Plugin names are lowercase letters, numbers and hyphens only; claude.ai rejects anything else.
- Add skills and commands under `ThinkTime/<slug>/` (or `Lateral/<slug>/`) and register their directories in the explicit arrays in that plugin's `plugin.json`.
- The `Lateral/` skills are copied verbatim from published technique sources; keep their attribution.
- Bump the plugin version in its `plugin.json` and the marketplace plugin entry for every shipped change.
- Runtime paths in plugin content use `${CLAUDE_PLUGIN_ROOT}`.
- Tracked changes go through a feature branch and pull request.
