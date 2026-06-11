# Research: sources/llvm-project/clang/test/CIR/CodeGen/self-assign.c

Source group: `group-005061-9cb7958c2be6`
Grouped report: `Docs/researches/groups/group-005061-9cb7958c2be6_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/self-assign.c`
Purpose: regression test for self-initialization `struct S s = s;`, which is UB but intentionally accepted by Clang. Important symbols are aggregate `S`, `cir.copy %S to %S`, and the corresponding `llvm.memcpy` from/to the same pointer. Integration role: this ensures CIR preserves OGCG behavior for a known oddball source pattern used by external tests. Risks/study notes: optimizers may dislike self-copy idioms; the point is acceptance and faithful lowering, not semantic sanitization.
