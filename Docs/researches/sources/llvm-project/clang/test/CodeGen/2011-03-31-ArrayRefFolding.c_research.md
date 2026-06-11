# Research: sources/llvm-project/clang/test/CodeGen/2011-03-31-ArrayRefFolding.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2011-03-31-ArrayRefFolding.c`
Purpose: regression for folding `(cfun + 0)` in a null check without losing pointer semantics. Important symbol is `extern struct t *cfun;`; check expects `icmp ne ptr`.
