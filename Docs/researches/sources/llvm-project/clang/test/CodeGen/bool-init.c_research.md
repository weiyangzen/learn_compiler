# Research: sources/llvm-project/clang/test/CodeGen/bool-init.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bool-init.c`
Purpose: verifies global `_Bool` initialization uses storage type `i8`. The single declaration `_Bool test = &test;` should emit `i8 1`, proving pointer-to-bool constant initialization is normalized in memory form. Integration role: complements `bool-convert.c` for initializer lowering. Risk/study note: tiny but ABI-visible.
