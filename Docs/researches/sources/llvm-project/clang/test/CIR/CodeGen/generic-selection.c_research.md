# Research: sources/llvm-project/clang/test/CIR/CodeGen/generic-selection.c

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/generic-selection.c`
- Purpose: checks compile-time `_Generic` selection in C and that only the chosen arm’s constant is emitted.
- Important symbols: local `a`, result `r`, `_Generic(a, ... int: 3 ...)`.
- Dependencies/integration: confirms CIR constant folding before lowering; LLVM and OGCG both reduce to `store i32 3`.
- Risks/study notes: only the lvalue `int` case is covered; no qualifiers, arrays, or default-arm-only behavior are exercised.
