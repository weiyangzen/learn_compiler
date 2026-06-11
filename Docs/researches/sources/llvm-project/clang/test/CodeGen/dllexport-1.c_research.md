# Research: sources/llvm-project/clang/test/CodeGen/dllexport-1.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/dllexport-1.c`
Purpose: checks `__declspec(dllexport)` on const globals across MSVC vs non-Windows triples, including tentative definitions and extern initializer warning behavior. Symbols `x`, `y`, `z`, `main`; integration role is storage/export decoration correctness.
