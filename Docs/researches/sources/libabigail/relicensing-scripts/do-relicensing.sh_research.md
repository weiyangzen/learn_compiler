# Research: sources/libabigail/relicensing-scripts/do-relicensing.sh

Source group: `group-004734-b7c96be65bc4`
Grouped report: `Docs/researches/groups/group-004734-b7c96be65bc4_research.md`

## `sources/libabigail/relicensing-scripts/do-relicensing.sh`
- Purpose: driver for relicensing work. It reads `relicensing-scripts/files-with-lgplv3.txt`, filters lines starting with `.`, and prints `replace-spdx-license.sh` commands to migrate `LGPL-3.0-or-later` to `Apache-2.0 WITH LLVM-exception`.
- Important behavior: it only `echo`es commands; it does not execute them. The input list is expected to contain relative paths rooted at `.`.
- Dependencies/integration: depends on `grep`, shell `while read`, and the sibling script `relicensing-scripts/replace-spdx-license.sh`.
- Risks/study notes: hard-coded relative paths mean it is sensitive to current working directory. Because it emits commands instead of running them, a caller must explicitly pipe/eval the output. `read file` and later quoting are adequate for output generation, but input parsing still depends on newline-delimited paths.
