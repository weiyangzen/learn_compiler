# Research: sources/llvm-project/clang/test/AST/implicit-cast-dump.c

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/implicit-cast-dump.c`
Minimal AST-dump regression ensuring integer literal `0` becomes `NullToPointer` when passed to `void*` and `void* const` parameters. It is a narrow guard on implicit-cast classification.
