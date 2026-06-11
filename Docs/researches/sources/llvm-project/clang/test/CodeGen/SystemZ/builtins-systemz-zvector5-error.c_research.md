# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector5-error.c

Source group: `group-005719-a6720cbf085b`
Grouped report: `Docs/researches/groups/group-005719-a6720cbf085b_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector5-error.c`
- Purpose: negative test for z17 `vec_evaluate` builtin requiring an immediate truth-table selector.
- Important symbols: `test_integer` calls `vec_evaluate(..., idx)` over almost every vector element kind, including 128-bit and bool vectors.
- Configuration: `-target-cpu z17`, syntax-only verify.
- Dependencies: `<vecintrin.h>` overloads and `__builtin_s390_veval` diagnostics.
- Integration role: confirms non-constant fourth argument is rejected consistently across overloads and that header candidate notes remain exposed.
- Risks: expected note counts reference header layout; broad overload coverage means header edits can cause many failures at once.
- Study notes: shows `vec_evaluate` is meant as an immediate-controlled ternary logic primitive, not a runtime-selected operation.
