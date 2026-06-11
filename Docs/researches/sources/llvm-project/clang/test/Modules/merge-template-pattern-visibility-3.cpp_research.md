# Research: sources/llvm-project/clang/test/Modules/merge-template-pattern-visibility-3.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/merge-template-pattern-visibility-3.cpp`
Purpose/role: same visibility theme as `-2`, but for ordinary function templates across three modules `A`, `B`, `C`. Important symbols/configuration: each module defines `template<typename T> void f(const T&) { T::error; }`, TU first loads `A` and has local `inline void f() {}`, then imports `C` and calls `f(n)` expecting the pattern-visibility error. Dependencies/integration: self-contained pragma modules. Risks/study notes: helps separate overload resolution from pattern visibility failure.
