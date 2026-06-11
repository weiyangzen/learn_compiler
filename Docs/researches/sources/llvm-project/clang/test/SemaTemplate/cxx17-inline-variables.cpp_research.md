# Research: sources/llvm-project/clang/test/SemaTemplate/cxx17-inline-variables.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/cxx17-inline-variables.cpp`
Purpose: tests inline/static constexpr variable template/member instantiation in C++17, including explicit instantiation and delayed member-template instantiation.

- Configuration: `%clang_cc1 -std=c++17 -verify`.
- Important symbols: `DominatorTreeBase::IsPostDominator`, `CompleteType::X::arr`, `A<T>::n/m`, `InlineAuto`, `PartialInlineAuto`, and `Foo<>::kFilename`.
- Dependencies: C++17 inline variables, constexpr member initialization, and member template instantiation timing.
- Integration role: ensures inline constexpr members are usable as constants without requiring out-of-line definitions, and that static data member templates are instantiated lazily.
- Risks: `GH140773` is specifically about avoiding premature instantiation of a problematic member template initializer.
- Study notes: compare `A<T>::n` vs `A<T>::m`; one is non-inline constexpr with out-of-line definition, the other inline constexpr.
