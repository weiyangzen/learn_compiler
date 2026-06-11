# Research: sources/llvm-project/clang/test/CodeGen/push-hidden-visibility-subclass.cpp

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/push-hidden-visibility-subclass.cpp`
Purpose: checks that `#pragma GCC visibility push(hidden)` causes the subclass vtable symbol to be hidden. Important symbols are abstract `Base`, derived `Child`, and `test`; dependency is C++ ABI vtable emission and visibility propagation. Integration role: ensures hidden visibility affects implicitly emitted RTTI/vtable artifacts, not just functions; risk is C++ ABI detail sensitivity.
