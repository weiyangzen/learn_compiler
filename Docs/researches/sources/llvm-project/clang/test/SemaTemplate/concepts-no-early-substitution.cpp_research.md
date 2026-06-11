# Research: sources/llvm-project/clang/test/SemaTemplate/concepts-no-early-substitution.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/concepts-no-early-substitution.cpp`
No-diagnostics test that concepts do not trigger early substitution into expressions that should be checked only during satisfaction. `HasMemberBegin`, `GetBegin::operator()`, `Concept`, and `View<T3>::operator bool()` together build a path where `begin(getSubrange())` becomes valid only through another constrained operation. Integration role is delayed constraint checking and avoidance of premature hard errors.
