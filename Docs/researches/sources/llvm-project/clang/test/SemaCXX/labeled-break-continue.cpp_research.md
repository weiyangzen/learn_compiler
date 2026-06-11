# Research: sources/llvm-project/clang/test/SemaCXX/labeled-break-continue.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/labeled-break-continue.cpp`
Purpose: checks legality of named-loop `break`/`continue` targets and rejects use from loop initializers or nested lambdas where the label is not an enclosing loop/switch. Symbols/config: global array `a`, struct `S`, functions `f1`-`f3`. Dependencies/integration: syntax/semantic regression for the `-fnamed-loops` extension in C++20 mode. Risks/study: good contrast with the constexpr file; this one focuses on scope/target validation only.
