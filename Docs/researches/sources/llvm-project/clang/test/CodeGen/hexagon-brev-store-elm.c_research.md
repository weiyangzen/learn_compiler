# Research: sources/llvm-project/clang/test/CodeGen/hexagon-brev-store-elm.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/hexagon-brev-store-elm.c`
Purpose: tests dead-store elimination opportunities around Hexagon bit-reversed load builtins when the temporary destination is or is not subsequently observable by address. Symbols are `brev_store_elimination_test1..4`, plus externs `add` and `sub`. Dependencies are builtin lowering and optimization of destination temporaries in IR generation or later passes. Integration role is correctness-plus-optimization: stores should vanish when the temp is only a value, but remain when its address escapes.
