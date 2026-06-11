# Research: sources/llvm-project/clang/test/DebugInfo/KeyInstructions/init-member-memcopyable-2.cpp

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/init-member-memcopyable-2.cpp`
Purpose: checks synthesized copy ctor/assignment for `g` attach key-instruction metadata to a memcpy of adjacent trivial members `h` and `i` after non-trivial member `e f` is handled normally. Symbols: `_ZN1gaSERKS_`, `_ZN1gC2ERS_`, `llvm.memcpy`, `[[gnu::nodebug]]` helper. Risk/study: depends on Clang deciding the tail subobject is memcpy-able and on line 11 remaining the source anchor.
