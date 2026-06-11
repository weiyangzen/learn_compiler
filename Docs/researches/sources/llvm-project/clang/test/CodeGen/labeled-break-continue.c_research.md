# Research: sources/llvm-project/clang/test/CodeGen/labeled-break-continue.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/labeled-break-continue.c`
Purpose: C2y regression suite for labeled `break`/`continue` across `while`, `for`, `do`, nested loops, and switch. Functions `f1`-`f7` assert exact CFG structure with label blocks like `l1`, `l2`, etc. Dependencies are `-std=c2y`, IR emission, and precise control-flow lowering. Integration role: protects new language-feature semantics at the CFG level. Risk/study note: the test is about jump targets, not values; nested labeled control transfer is the main edge case.
