# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-offset-of.cpp

Source group: `group-005068-178579f3fa81`
Grouped report: `Docs/researches/groups/group-005068-178579f3fa81_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-offset-of.cpp`
- Purpose: validates compile-time lowering of `__builtin_offsetof` in C++20 for direct fields and nested array-element/member paths.
- Important symbols: `Struct`, `StructWithArray`; expected constants are materialized into locals (`0/4/8/16` and `0/124/248/376`), so the test implicitly checks layout computation and nested indexing arithmetic.
- Dependencies/integration/risk/study notes: fully front-end constant-folding; risks are struct layout/packing assumptions or incorrect path offset accumulation through multi-dimensional arrays.
