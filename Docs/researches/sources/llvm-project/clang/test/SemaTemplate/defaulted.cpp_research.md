# Research: sources/llvm-project/clang/test/SemaTemplate/defaulted.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/defaulted.cpp`
Purpose: minimal regression that defaulted `<=>` implies usable `operator==` in a class template.

- Configuration: C++20 `-verify`, no diagnostics.
- Important symbols: `SpaceshipImpliesEq::A`, defaulted `operator<=>`, `f()`.
- Dependencies: C++20 comparison synthesis.
- Integration role: checks synthesized equality is available in a templated class when three-way comparison is defaulted.
- Risks: tiny but tied to comparison synthesis rules.
- Study notes: `static_assert(A<int>().f())` is the whole proof.
