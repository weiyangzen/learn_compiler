# Research: sources/llvm-project/clang/test/SemaTemplate/cxx2a-constraint-caching.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/cxx2a-constraint-caching.cpp`
Purpose: regression for caching of constraint-satisfaction results.

- Configuration: C++2a `-verify`, `expected-no-diagnostics`.
- Important symbols: concept `C`, function template `foo`, namespace `a::f`.
- Dependencies: constraint evaluation cache and lookup results.
- Integration role: proves that after a constraint is first satisfied, later introduction of another overload of `f` does not invalidate previously cached satisfaction for the same substituted expression.
- Risks: this intentionally depends on memoization behavior; changes in when Clang caches or re-evaluates constraints would affect it.
- Study notes: the second `a::f(A, int=2)` makes later calls ambiguous in normal lookup, but the cached constraint result must still preserve acceptance.
