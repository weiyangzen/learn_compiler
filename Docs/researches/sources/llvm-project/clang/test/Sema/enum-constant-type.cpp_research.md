# Research: sources/llvm-project/clang/test/Sema/enum-constant-type.cpp

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/enum-constant-type.cpp`
Small C++ no-diagnostics test that enumerator values can reference prior enumerators across enum types. `E1`/`E2` with `E22 = E11` and `E23 = E21 + E22` pin constant-expression typing without spurious `-Wenum-compare`. Integration role is regression coverage for enumerator constant typing.
