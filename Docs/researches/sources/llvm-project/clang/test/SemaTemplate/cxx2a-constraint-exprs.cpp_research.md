# Research: sources/llvm-project/clang/test/SemaTemplate/cxx2a-constraint-exprs.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/cxx2a-constraint-exprs.cpp`
Purpose: focused test for unevaluated-then-substituted behavior of constraint expressions, versus constant-evaluated cases that should instantiate and diagnose.

- Configuration: C++2a `-verify`.
- Important symbols: variable template `f<T> = T::value`, namespaces `unevaluated` and `constant_evaluated`.
- Dependencies: concept/constraint substitution rules and constant evaluation.
- Integration role: distinguishes “false short-circuits before bad substitution matters” from “constraint expression itself needs instantiation/evaluation and should emit notes”.
- Risks: diagnostics quality is important here; the same bad expression is reused in multiple syntactic contexts (`concept`, `requires`, nested `requires`, member function).
- Study notes: `unevaluated` should fail only because `false` is false; `constant_evaluated` should actually instantiate `f<int[N]>` and report the array-type/member-access error path.
