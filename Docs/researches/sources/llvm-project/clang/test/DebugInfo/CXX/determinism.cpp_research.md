# Research: sources/llvm-project/clang/test/DebugInfo/CXX/determinism.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/determinism.cpp`
Purpose: ensures debug-info emission is deterministic across repeated compiles of a template-heavy TU. Key symbols are recursive template `C<N>::f<M>()` and `int x = C<0>().f<64>();`. Integration is metadata ordering stability.
