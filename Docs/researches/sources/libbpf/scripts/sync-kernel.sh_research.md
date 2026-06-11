# Research: sources/libbpf/scripts/sync-kernel.sh

Source group: `group-004752-8a1abef71386`
Grouped report: `Docs/researches/groups/group-004752-8a1abef71386_research.md`

## `sources/libbpf/scripts/sync-kernel.sh`
Purpose: high-complexity maintenance script for syncing libbpf from Linux kernel trees. It identifies relevant commits, cherry-picks them onto a squashed baseline, rewrites paths into libbpf repo layout, applies patches into the libbpf repo, regenerates helper artifacts, updates checkpoints/mailmap, and verifies resulting content parity.

Important symbols/configuration: required args `<libbpf-repo> <kernel-repo> <bpf-branch>`, overridable baselines `BPF_NEXT_BASELINE`, `BPF_BASELINE`, manual mode `MANUAL_MODE`, large `PATH_MAP` mapping Linux tree paths to libbpf repo paths, exclusion regexes, and `LIBBPF_TREE_FILTER` for `git filter-branch` path rewriting plus UAPI include normalization. Core helpers are `commit_desc`, `commit_signature`, `cherry_pick_commits`, and `cleanup`.

Dependencies/integration: heavy dependence on git plumbing (`rev-list`, `commit-tree`, `filter-branch`, `format-patch`, `am`, `cherry-pick`), Linux `scripts/bpf_doc.py`, and the repo checkpoint files. It also calls `mailmap-update.sh` and regenerates `src/bpf_helper_defs.h`.

Risks/study notes: this script is powerful and invasive, with many branches/tags created and deleted, interactive prompts on ambiguity/conflicts, and multiple history-rewriting steps. `git filter-branch` is slow/deprecated but used here as the main transformation engine. The final consistency diff against a transformed Linux view is the main integrity guardrail.
