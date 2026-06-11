# Research: sources/llvm-project/clang/test/SemaCXX/offsetof-0x.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/offsetof-0x.cpp`
C++11 `__builtin_offsetof` test for non-standard-layout warnings, including nested member access into a non-standard-layout field. `StandardLayout` ensures no false positive. ABI relevance is record-layout querying; interpreter duplication checks consistency with the new constant interpreter.
