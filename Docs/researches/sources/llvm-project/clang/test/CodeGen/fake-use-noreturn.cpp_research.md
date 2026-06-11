# Research: sources/llvm-project/clang/test/CodeGen/fake-use-noreturn.cpp

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/fake-use-noreturn.cpp`
Purpose: checks function-level fake uses still appear when control flow contains nested early returns and no trailing “normal” insertion point. Symbols `foo(int)` and `C::bar(int)` are minimal CFG regressions.
