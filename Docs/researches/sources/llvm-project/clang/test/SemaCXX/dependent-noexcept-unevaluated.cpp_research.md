# Research: sources/llvm-project/clang/test/SemaCXX/dependent-noexcept-unevaluated.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/dependent-noexcept-unevaluated.cpp`
Purpose: verifies dependent `noexcept(...)` expressions in unevaluated/member contexts do not force invalid copy operations. Symbols are `declval`, `swap`, `array<T,N>::swap`, and `DefaultOnly`. Integration role: ensures `noexcept` checking respects unevaluated semantics while still forming the right dependent expression; risk is premature instantiation of deleted copy members.
