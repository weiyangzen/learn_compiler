# Research: sources/llvm-project/clang/test/Analysis/diagnostics/shortest-path-suppression.c

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/diagnostics/shortest-path-suppression.c`
Suppression test for `suppress-null-return-paths=true` in the presence of a loop/cycle. Repeated `returnNull()` calls should not produce a final null-deref report, even though the sink is reachable.
