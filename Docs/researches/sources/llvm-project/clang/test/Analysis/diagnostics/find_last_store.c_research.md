# Research: sources/llvm-project/clang/test/Analysis/diagnostics/find_last_store.c

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/diagnostics/find_last_store.c`
Targeted diagnostic-visitor regression for short-circuit null dereference in `(e || e->b)`. The analyzer should report the dereference path directly rather than manufacturing misleading “last store” notes for `e`.
