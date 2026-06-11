# Research: sources/llvm-project/clang/test/SemaTemplate/deferred-concept-inst.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/deferred-concept-inst.cpp`
Purpose: regression for deferred concept instantiation in CRTP member constraints.

- Configuration: C++2a `-verify -fsyntax-only -Wno-unused-value`; no diagnostics.
- Important symbols: `CRTP<D>::call_foo`, nested `requires(D &v) { v.foo(); }`, `Test`.
- Dependencies: constrained member functions, requires-expressions, CRTP.
- Integration role: ensures member constraint checking is deferred until a concrete derived type exists, then succeeds for `Test`.
- Risks: small but representative of delayed substitution in CRTP patterns.
- Study notes: this is a clean “constrained CRTP call-through” example.
