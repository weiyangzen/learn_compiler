# Research: sources/llvm-project/clang/test/CodeGenCXX/x86_64-arguments-avx.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/x86_64-arguments-avx.cpp`
Purpose: check x86_64 ABI classification of AVX vector-containing classes/unions, including when unions stay register-passable and when they fall back to byval memory passing. Important symbols are `PR22753`, `UU1`, `UU2`, and `test3::U`. Dependencies are x86_64 SysV ABI classification with AVX enabled. Study note: the contrast between register-returned vector-like unions and the byval case in `test3` is the main learning point.
