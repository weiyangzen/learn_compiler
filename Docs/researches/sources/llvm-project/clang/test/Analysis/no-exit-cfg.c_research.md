# Research: sources/llvm-project/clang/test/Analysis/no-exit-cfg.c

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/no-exit-cfg.c`
Purpose: regression for CFGs with no path to the exit block due to an infinite goto loop. Integration role is solver robustness when every path stays inside the loop; there are no diagnostics by design.
