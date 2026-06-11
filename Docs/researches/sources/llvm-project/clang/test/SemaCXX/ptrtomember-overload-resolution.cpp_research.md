# Research: sources/llvm-project/clang/test/SemaCXX/ptrtomember-overload-resolution.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ptrtomember-overload-resolution.cpp`
Positive test for pointer-to-member overload ranking, specifically standard conversion ranking across inheritance chains. Symbols `f`, `g`, `pmfa/pmfb/pmfc`, and `X::operator pmf*` check that `&A::Ai` selects the better target and that `B::* -> C::*` beats `A::* -> C::*`. Integration role is overload resolution correctness in Sema; risk is low but the inheritance ladder is easy to misread, so it is useful study material for standard ranking rules.
