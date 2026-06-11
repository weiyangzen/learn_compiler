# Research: sources/llvm-project/clang/test/PCH/delayed-template-with-pragma.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/delayed-template-with-pragma.cpp`
Purpose: regression for template bodies containing Clang/OpenMP/unused pragmas under delayed template parsing and PCH. Important symbols are template `a(T)`, a `#pragma clang loop unroll_count(4)` loop, `#pragma omp simd` loop, and `#pragma unused`. Dependencies/integration: pragma AST/metadata generation when template body is parsed later than PCH creation. Risk/study note: expected warning for unused `zz` proves local diagnostics still work after delayed parse.
