# Research: sources/llvm-project/clang/test/CodeGen/catch-nullptr-and-nonzero-offset-in-offsetof-idiom.c

Source group: `group-005762-612fe9456360`
Grouped report: `Docs/researches/groups/group-005762-612fe9456360_research.md`

## `sources/llvm-project/clang/test/CodeGen/catch-nullptr-and-nonzero-offset-in-offsetof-idiom.c`
- Purpose: regression test that the common null-based `offsetof` idiom is folded safely and not instrumented as pointer overflow.
- Important symbols/configuration: `get_offset_of_y_naively` computes `&(((struct S *)0)->y)` cast to `uintptr_t`; `get_offset_of_y_via_builtin` uses `__builtin_offsetof`; both must return constant `4`.
- Dependencies/integration: depends on Clang constant-folding and the frontend’s special handling of offset computation patterns in both C and C++.
- Risks/study notes: this file is a narrow ABI/layout test too, because it implicitly locks in `struct S { int x, y; }` field offset on the target triple.
