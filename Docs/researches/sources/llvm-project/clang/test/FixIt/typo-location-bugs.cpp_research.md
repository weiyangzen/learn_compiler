# Research: sources/llvm-project/clang/test/FixIt/typo-location-bugs.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/typo-location-bugs.cpp`
Purpose: location-accuracy regression for typo suggestions in overload/default-arg and base-class scope cases. Symbols/config: `A::f`, `B::Foo`, `did you mean`. Deps/integration: typo correction anchored to call sites. Risks/study: wrong source ranges here would corrupt applied fixes.
