# Research: sources/llvm-project/clang/test/SemaCXX/typo-correction-cxx11.cpp

Source group: `group-006079-b9aa16f958c5`
Grouped report: `Docs/researches/groups/group-006079-b9aa16f958c5_research.md`

## `sources/llvm-project/clang/test/SemaCXX/typo-correction-cxx11.cpp`
C++11 typo-correction regression file focused on parser recovery in newer syntax forms. `PR23186` checks that a bad correction in `decltype(ned)` does not poison later AST/type-info logic inside a template; `PR23140` and `PR18854` cover undeclared identifiers in lambda/member-pointer-ish syntax and range-for with an `auto` loop variable plus `__alignof__(Functor)`. `NewTypoExprFromResolvingTypoAmbiguity` verifies Clang does not silently “fix” `new_annotation` incorrectly in a member-access context. Integration role is robust typo recovery in C++11 constructs that create complex dependent or synthesized types. Risk is recovery contaminating AST invariants, especially around `decltype`, lambdas, and range-for desugaring.
