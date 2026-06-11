# Research: sources/llvm-project/clang/test/CIR/CodeGen/gnu-null.cpp

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/gnu-null.cpp`
- Purpose: checks lowering of GNU `__null` as integer zero and null pointer, depending on destination type.
- Important symbols: locals `a` and `b` in `gnu_null_expr`.
- Dependencies/integration: verifies CIR chooses `#cir.int<0>` for `long` and `#cir.ptr<null>` for pointer target, matching LLVM/OGCG stores.
- Risks/study notes: this is GNU-extension coverage only; no overload-resolution or template interaction is exercised.
