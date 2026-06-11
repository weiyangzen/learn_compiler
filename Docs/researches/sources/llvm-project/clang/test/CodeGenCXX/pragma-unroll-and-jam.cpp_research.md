# Research: sources/llvm-project/clang/test/CodeGenCXX/pragma-unroll-and-jam.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-unroll-and-jam.cpp`
Covers `#pragma unroll_and_jam`, counted form, `nounroll_and_jam`, and coexistence with ordinary unroll pragmas. The key risk is emitting the correct distinct metadata for outer vs inner loops and for combined unroll directives.
