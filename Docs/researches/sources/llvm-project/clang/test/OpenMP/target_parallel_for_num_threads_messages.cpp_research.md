# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_num_threads_messages.cpp

Source group: `group-005934-698c827da398`
Grouped report: `Docs/researches/groups/group-005934-698c827da398_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_num_threads_messages.cpp`
Purpose: semantic and parse coverage for `num_threads(...)` on `target parallel for`.

Important symbols/configuration: `tmain<T, S, N>` exercises template-dependent expressions and constant evaluation; `foobool`, incomplete `S1`, and `argv[1]=2` cases cover type checking, non-values, malformed expressions, duplicate clauses, and strict positivity. `main` duplicates the cases with concrete `int` and adds a deliberately malformed nested `num_threads(tmain<...>` expression to force template-instantiation notes.

Dependencies/integration role: `-verify` only; no runtime. It targets the front-end’s clause parser and semantic checker for integral-expression requirements and duplicate clause rejection.

Risks/study notes: constant-evaluation diagnostics depend on template arguments (`N`) and concrete type substitution. This file is useful if investigating where Clang distinguishes “not a value” from “wrong type” from “nonpositive integer” for clause expressions.
