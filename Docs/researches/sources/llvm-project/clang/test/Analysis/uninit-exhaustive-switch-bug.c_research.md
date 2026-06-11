# Research: sources/llvm-project/clang/test/Analysis/uninit-exhaustive-switch-bug.c

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/uninit-exhaustive-switch-bug.c`
- `Purpose:` Regression that an exhaustive `switch` initializes a variable on all reachable paths.
- `Key symbols/config:` `switch (test & 0x1)` covers `case 0` and `case 1`, assigns `value = 0`, then uses `offset += value`.
- `Dependencies/integration:` Pure `core` no-diagnostic test.
- `Risks/study notes:` Guards analyzer completeness reasoning for small integral partitions.
