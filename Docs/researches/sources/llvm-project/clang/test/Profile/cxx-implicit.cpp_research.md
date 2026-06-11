# Research: sources/llvm-project/clang/test/Profile/cxx-implicit.cpp

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/cxx-implicit.cpp`
Purpose: ensures implicit special members generated for base classes are not instrumented, while explicit/defaulted members on `Derived` are. Important symbols are implicit `Base` constructors/assignments versus visible `Derived` ctors and assignment operators. Integration role: keeps profiling limited to user-authored or explicitly defaulted code where intended. Risk/study note: the test is sensitive to when Clang considers a function “implicit” versus “defaulted but emitted”.
