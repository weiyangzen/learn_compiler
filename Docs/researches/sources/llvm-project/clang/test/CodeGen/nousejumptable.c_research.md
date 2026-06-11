# Research: sources/llvm-project/clang/test/CodeGen/nousejumptable.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/nousejumptable.c`
Purpose: checks `-fno-jump-tables` maps to `"no-jump-tables"="true"` on generated functions.  
Important symbols/configuration: only `main`.  
Dependencies/integration: option-to-function-attribute lowering.  
Risks/study notes: simple attribute plumbing test.
