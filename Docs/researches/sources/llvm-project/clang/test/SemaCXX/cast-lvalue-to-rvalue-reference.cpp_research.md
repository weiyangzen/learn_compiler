# Research: sources/llvm-project/clang/test/SemaCXX/cast-lvalue-to-rvalue-reference.cpp

Source group: `group-006064-e189ba78c6a0`
Grouped report: `Docs/researches/groups/group-006064-e189ba78c6a0_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cast-lvalue-to-rvalue-reference.cpp`
Purpose: smoke test for casting an lvalue object to unrelated reference types. Important symbols: `S`, `x`, `y1`, `y2`, `z1`. Dependencies/config: C++11 no-diagnostics test. Integration role: preserves existing acceptance of these cast forms. Risks/study notes: this is mostly a regression pin for current behavior.
