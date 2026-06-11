# Research: sources/llvm-project/clang/test/Analysis/cxx-inherited-ctor-init-expr.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/cxx-inherited-ctor-init-expr.cpp`
Tests inherited-constructor modeling. `B` and `C` inherit `A`/`B` constructors via `using`, the analyzer must propagate initialized base state, and the file also records current false paths for `S` copies plus a past crash when an inherited ctor is called with an uninitialized argument.
