# Research: sources/llvm-project/clang/test/SemaCXX/new-array-size-conv.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/new-array-size-conv.cpp`
- `Purpose / integration`: Tests implicit conversion rules for array-new bounds from user-defined types convertible to integral or enum types.
- `Key points`: `ValueInt`, `ValueEnum`, `ValueBoth`, and `TwoValueInts` distinguish accepted conversions, C++03 extension warnings, and ambiguous-conversion errors. Useful for the exact “array size expression” conversion rule.
