# Research: sources/llvm-project/clang/test/Sema/warn-fortify-scanf.c

Source group: `group-006058-08d13b801705`
Grouped report: `Docs/researches/groups/group-006058-08d13b801705_research.md`

## `sources/llvm-project/clang/test/Sema/warn-fortify-scanf.c`
- Purpose: tests compile-time overflow diagnostics for `scanf`-family width specifiers against known destination buffer sizes.
- Important symbols: `scanf`, `sscanf`, `fscanf`; buffers `buf10`, `buf20`, `buf30`; format cases for `%s`, scansets `%[a]`, and `%c`.
- Dependencies/integration: macOS target; also incidentally expects null-argument diagnostics on `fscanf(0, ...)`.
- Risks/study notes: important detail is that `%s` and scansets require room for a terminator, while `%c` width consumes raw characters without that extra byte.
