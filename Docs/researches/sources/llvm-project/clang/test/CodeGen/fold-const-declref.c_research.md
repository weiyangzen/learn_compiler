# Research: sources/llvm-project/clang/test/CodeGen/fold-const-declref.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/fold-const-declref.c`
Purpose: regression that a const initialized from a non-ICE expression path does not crash constant folding/IR generation. `main` triggers expected warnings via `__max / 0`; study note is this is about safe handling of declrefs during folding.
