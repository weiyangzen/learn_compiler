# Research: sources/llvm-project/clang/test/CodeGenCXX/may_alias.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/may_alias.cpp`
A focused TBAA test for `__attribute__((may_alias))` applied to an enum and to alias templates inside `A<T>`, checking that loads in `foo`, `goo`, and `hoo` use omnipotent-char-style metadata. Its integration role is metadata correctness rather than functional codegen; the main risk is loss of `may_alias` through template aliases or enum typedef indirection, which would incorrectly strengthen alias analysis.
