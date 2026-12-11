---
name: mana-orchestrate
description: "The Grail grants wishes; Mana Orchestrate makes the mana flow to the right place at the right moment. It brings Einzbern, project memory, into Claude Code, Codex, Kiro, Antigravity, OpenCode and DeepSeek Harness: recall before you start, write results back to the work item, record decisions as minutes, keep lessons as cards. Where Einzbern is not installed yet, it is the wizard: install, restore, update, migrate, uninstall, health check. Use for Einzbern-managed coding, work items, knowledge cards, minutes, .ether, Atelier, installation or updates."
---

# Mana Orchestrate

Navigation for Einzbern 5.9.4: generated.

Execution protocol: tcrn.host-execution-request.v1.

## Navigation

Root: `EINZBERN_HOME` or `~/.einzbern`. Flags: `e <verb> --help`; --at UTC. Read engine bundle `specs/` beside `scripts/`, not this Skill.

Local writes queue together, not cross-device exclusion. Remote submission: serial handoff. Dot installs no native hook, lifecycle manager or sync service.

| Moment | Verb | What to do |
| --- | --- | --- |
| Starting work | `recall`, `recall-read`, `rule-list` | `recall --view candidates --query "<task>" --at <UTC>`. Rephrase if useful. `recall-read --refs` is optional. Sessions read their live work. Rules: `specs/work-practices-v1.md`; Kiro: `references/kiro-specs.md`; Dot blocker/privacy-publication: `specs/dot-rules-v1.md`. |
| Reuse or draft | `work-list`, `work-draft` | Read the live INIT and its work tree. Keep development repairs in that INIT and reuse existing work. Keep inherited constraints and one acceptance record. Types/stages: `specs/work-content-v1.md`. |
| Full text | `work-show`, `work-content-context`, `minutes-show`, `work-project-context`, `execution-prepare`, `execution-record`, `execution-evidence` | each target's `handoff` for dispatch/gates (`EINZBERN_PROJECT_CONTEXT`); Unresolved targets block dependent work. `--execution-request`: `dispatchAdmitted=true`, selected runner/model/effort. Keep that selection, raw stdout/stderr/exit code; `execution-evidence --from-file <json>`. Evidence validation grants no execution permission. `specs/context-v1.md`, `specs/dispatch-admission-evidence-v1.md`. |
| Native dispatch (Codex, Claude, dot, Kiro CLI, Antigravity, Devin, OpenCode) | `execution-policy-resolve`, `execution-host-prepare`, `execution-host-record`, `execution-host-evidence`, `execution-codex-peer-record`, `execution-codex-peer-evidence`, `execution-antigravity-swarm-record`, `execution-antigravity-swarm-evidence` | Class fallback/hard limits. normal prompt reports. Parent reads before dispatch, child reads before work. scope/permission, targets=[], machine-assembled raw returns/reports. Dot model selection is host-managed. Host Integrations/controller details: specs/kiro-host-v1.md, docs/antigravity-swarm-controller.md, specs/devin-host-v1.md, specs/opencode-host-v1.md. attempt association and failure outcomes: --binding/--prior; unknown/cancel/finality/review: specs/host-fallback-v1.md. |
| Shared submit | `shared-submit-plan`, `shared-submit-evidence`, `shared-submit-advisory-read`, `shared-submit-advisory-write` | Complete baseline; one complete pre-submit refresh + engine reapply; serial handoff. segments before manifest; verify remote bytes; complete destination replay; observe release. Advisory is not a lock; absence/age grants nothing. Query unknown publication before retry. `specs/shared-submit-v1.md`. |
| Done | `work-transition`, `work-annotate` | Actor/readback. Pending != complete. Compare original source, behavior and assertions; structure is not semantic acceptance. Dot/local consumption separately; unavailable remains unverified. specs/batch-execution-v1.md. |
| Decision | `minutes-record` | As soon as you judge, record D1–Dn; end with `已记 <minutes key> Dn` (`Recorded <minutes key> Dn`); --supersedes/--withdraws/--coexists. |
| Lesson | `knowledge-create`, `knowledge-capture` | Capture at most five new sourced lessons; read back. Stable IDs, repository-relative evidence paths. No progress in AGENTS. |
| Config / UI | `settings-catalog`, `variable-list` | AGENTS: principles only. Scoped config; optional `design.authority`: specs/configuration-contract-v1.md. |

Coding: `specs/coding-style-v1.md`.

`e engine-list`: `current.version`.

## Core commands

work-list --full true shows content. work-create/work-batch write. `minutes-record --decisions-file <json>` accepts {text,title,tags} entries or strings. Check verifiedReadback/localCommitted, delivery.

Codex: After user confirms scope, create one bound Economy root; own it through independent INIT acceptance. Resolve Economy and each bounded Main child separately from current policy; a child never sets root model. On handoff receipt, the splitting conversation exits and stops polling. Keep in-flight peer; reconcile unknown starts before retry. See docs/codex-native-controller.md.

```sh
e() { node "${EINZBERN_HOME:-$HOME/.einzbern}/engine/einzbern.mjs" "$@"; }
w="$(e library-resolve --cwd "$PWD" | jq -r .libraryPath)"
p="$(e rule-list --project . | jq -r .projectId)"
e doctor --project . --codex-admission codex-admission.json
e rule-list --workspace="$w" --project-id="$p"
e work-show --workspace="$w" --external-key TCRN-CROSS-STORY-692
printf '%s' '["已核验 1,392 个文件"]' > decisions.json
e minutes-record --workspace="$w" --project-id="$p" --title check --summary done --decisions-file decisions.json --actor agent:codex --external-key m$(date +%s) --at "$(date -u +%FT%TZ)"
```

## Three steps

1. `npx skills add tpmoonchefryan/mana-orchestrate`.
2. Say "install Einzbern"; hooks or independent dot target: install.md.
3. Installation, policy changes, restoration and publication need their own approvals. Dot: references/owner-extensions.md.

## Install-type tasks

`references/` (`install.md`, `restore.md`, `update.md`, `migrate.md`, `uninstall.md`, `doctor.md`); Dot: `owner-extensions.md`; never load them for any other work.
