# Research: sources/llvm-project/clang/test/SemaCXX/warn-zero-nullptr-cxx20.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-zero-nullptr-cxx20.cpp`
C++20 regression ensuring `-Wzero-as-null-pointer-constant` still fires inside rewritten comparison expressions involving `<=>`-style machinery and `strong_ordering`. The custom `_CmpUnspecifiedParam` emulates library implementation patterns without needing the real standard library.
