# Research: sources/llvm-project/clang/test/Analysis/disable-all-checks.c

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/disable-all-checks.c`
Driver behavior test for `-analyzer-disable-all-checks`. `buggy()` intentionally divides by zero but must stay silent, and disabling a nonexistent checker should emit a helpful error directing users to `-analyzer-disable-all-checks`.
