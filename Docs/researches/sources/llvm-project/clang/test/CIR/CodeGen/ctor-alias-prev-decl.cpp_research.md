# Research: sources/llvm-project/clang/test/CIR/CodeGen/ctor-alias-prev-decl.cpp

Source group: `group-005056-e9e3def07b71`
Grouped report: `Docs/researches/groups/group-005056-e9e3def07b71_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/ctor-alias-prev-decl.cpp`
- Purpose: verifies constructor alias generation still works when the constructor call site appears before the constructor definition.
- Important symbols/config: `B::B()` definition comes after `bar()`, but CIR still emits call to `C1` and later a private alias from `C1` to `C2`.
- Dependencies: `-mconstructor-aliases` and constructor alias emission/RAUW behavior.
- Integration role: guards declaration replacement logic so earlier call sites keep using the proper alias symbol.
- Risks: focused only on the default constructor with no bases or overload complexity.
- Study notes: the important property is symbol management order, not constructor body contents.
