# Research: sources/llvm-project/clang/test/SemaCXX/cxx2b-consteval-propagate.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2b-consteval-propagate.cpp`
- Purpose: exhaustive semantic test for C++2b immediate-function propagation, especially when `constexpr` entities become immediate because they contain non-constant `consteval` calls.
- Important symbols: baseline helpers `consteval int id(int)` and `constexpr char id(char)`; escalating templates `f`, `h`, `hh`, `g`; many namespace-scoped regressions (`GH63742`, `GH65985`, `GH66324`, `GH112677`, etc.) covering constructors, aggregates, lambdas, address-taking, inherited constructors, and heap-backed constant evaluation.
- Dependencies/configuration: four `RUN:` lines exercise both `-std=c++2a` and `-std=c++2b`, with and without `-fexperimental-new-constant-interpreter`; uses `-verify` annotations only.
- Integration role: guards Clang Sema rules that decide when a template/function/constructor is immediate, when calls are allowed in constant expressions, and how diagnostics explain escalation paths.
- Risks/study notes: this file is regression-heavy and intentionally mixes accepted and rejected forms; key study theme is “already constant” vs “requires runtime input”, plus special cases like address-of `consteval`, default member initializers, defaulted constructors, `if consteval`, and heap objects returned from `consteval`.
