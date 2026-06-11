# Research: sources/llvm-project/clang/test/SemaTemplate/anonymous-union.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/anonymous-union.cpp`
Regression for member lookup and base ambiguity when anonymous-union members are inherited along multiple paths. `T1<A>` inherits `T0` directly and through `A`, making `m0` ambiguous, while `rdar8635664::X<int>::inner` checks that anonymous-union members inside nested template classes are still found correctly. Integration-wise this touches lookup through injected anonymous members and base conversion ambiguity.
