# Research: sources/libbpf/scripts/mailmap-update.sh

Source group: `group-004752-8a1abef71386`
Grouped report: `Docs/researches/groups/group-004752-8a1abef71386_research.md`

## `sources/libbpf/scripts/mailmap-update.sh`
Purpose: regenerate libbpf’s `.mailmap` using contributor emails from the current git history and authoritative mappings from a Linux repo’s `.mailmap`.

Important symbols/configuration: positional args `<libbpf-repo> <linux-repo>`, derived paths `LIBBPF_MAILMAP` and `LINUX_MAILMAP`, helper `grep_lines`, and a temp file cleaned by `trap`. It gathers unique author emails from `git log --format='<%ae>'`, greps matching lines in Linux’s `.mailmap`, and writes the sorted unique result to libbpf’s `.mailmap`.

Dependencies/integration: requires running in a git checkout whose history should drive the selected emails; used by `sync-kernel.sh` after syncing commits.

Risks/study notes: matching is purely by exact email suffix regex and discards unmapped contributors, so output quality depends entirely on Linux `.mailmap` coverage. It overwrites `.mailmap` rather than merging with local-only entries.
