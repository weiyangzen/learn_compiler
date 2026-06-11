# Research: sources/llvm-project/clang/test/SemaCXX/microsoft-cxx0x.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/microsoft-cxx0x.cpp`
- `Purpose / integration`: Microsoft-compatibility diagnostics around C++11 narrowing and incomplete return types in `decltype`.
- `Key points`: Aggregate init `A var = { b };` warns on narrowing under MS mode; `PR13433` checks whether calling `make()` in a trailing `decltype` with incomplete return type is accepted only under MS-compatibility semantics. This file captures deliberate dialect divergence.
