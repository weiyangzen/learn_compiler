# Research: sources/llvm-project/clang/test/Modules/lambda-in-variable.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/lambda-in-variable.cpp`
Purpose/role: verifies stable merging and non-merging of lambdas appearing in variable templates, inline variables, and module imports. Important symbols/configuration: modules `a`, `b`, `c`; templates `A<T>::N<M>`, `N<T,M>`, `L<T,M>`, `Z<T>`; `MultipleLambdas`; many `static_assert`s and IR checks for separate guard/init functions. Dependencies/integration: cross-includes `a.h`, `b.h`, `c.h`, optionally local definitions in `use.cpp`. Risks/study notes: key nuance is that equivalent lambdas should merge across modules when semantically same, but instantiated lambdas with same ordinal/context must still stay distinct.
