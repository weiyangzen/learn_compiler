# Research: sources/llvm-project/clang/test/PCH/macro-undef.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/macro-undef.cpp`
Purpose: ensures macro undefinition affects later diagnostics and fix-its even when code is deserialized from PCH. `NULL` is defined before `f<T>` and undefined before `g<T>`; the same uninitialized-return warning should propose `= NULL` for `f` and `= 0` for `g`, proving token spelling is captured at definition time. Integration point is template body deserialization with fix-it text fidelity.
