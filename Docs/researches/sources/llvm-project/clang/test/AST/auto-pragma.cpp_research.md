# Research: sources/llvm-project/clang/test/AST/auto-pragma.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/auto-pragma.cpp`
Regression that `#pragma GCC visibility push(hidden)` does not leak `VisibilityAttr` onto an `auto`-typed variable in the AST dump. Integration role is a narrow interaction check between pragmas and deduced variables.
