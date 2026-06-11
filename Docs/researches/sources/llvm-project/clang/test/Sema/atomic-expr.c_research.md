# Research: sources/llvm-project/clang/test/Sema/atomic-expr.c

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/atomic-expr.c`
Purpose: validates generic expression semantics for atomic-qualified types in C/C2x, including arithmetic, comparisons, conditional expressions, assignment result types, member-access UB diagnostics on atomic aggregates, file-scope initialization, `nullptr_t` support, casts, and switch expressions. Important symbols are globals `data1/data2`, `func_01`..`func_19`, and dense `_Static_assert` type checks in `func_15` and `func_17`. Dependencies are standard-version modes, optional new constant interpreter, and diagnostics split between `expected` and `access`. Integration role: this is a semantic contract test for how `_Atomic` participates in ordinary C expression formation. Risks/study notes: atomic aggregate member access is intentionally diagnosed as UB only in evaluated reachable contexts; file-scope initialization exposes current constant-expression limitations (`FIXME` around `&ai`).
