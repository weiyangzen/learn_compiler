# Research: sources/llvm-project/clang/test/Analysis/ArrayBound/cplusplus.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/Analysis/ArrayBound/cplusplus.cpp`
C++-specific ArrayBound coverage using `new[]`, multidimensional `new`, references, and after-the-end reference formation. It validates that C++ allocation regions and reference semantics feed the same bound checker correctly, with one study note that path splitting after reference creation can hide a would-be warning.
