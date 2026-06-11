# Research: sources/llvm-project/clang/test/CXX/drs/cwg27xx.cpp

Source group: `group-005094-4df97a408e6c`
Grouped report: `Docs/researches/groups/group-005094-4df97a408e6c_research.md`

## `sources/llvm-project/clang/test/CXX/drs/cwg27xx.cpp`
Purpose: grouped 2700-series DR coverage, mostly C++20+ core language edge cases. Important symbols/config: explicit CTAD guide vs synthesized guide for arrays (`cwg2707`), incomplete downcast reference binding (`cwg2718`), pointer ordering / `<=>` on `void*` (`cwg2749`), layout compatibility with `[[no_unique_address]]` in unions and anonymous unions (`cwg2759`), string literal pointer comparison in constant expressions (`cwg2765`), constrained overload ordering (`cwg2770`), reinterpret-cast to ref function type (`cwg2780`), `requires` expression as function argument (`cwg2785`), hidden/ambiguous `g` from dependent bases plus explicit object param overload (`cwg2789`), and C++26 static_assert message from constexpr string object (`cwg2798`). Dependencies/integration: Sema, constant evaluator, builtins, and some future-standard diagnostics. Risks/study notes: `cwg2765` carries multiple `FIXME`s around constexpr pointer comparisons, so expectation churn is likely.
