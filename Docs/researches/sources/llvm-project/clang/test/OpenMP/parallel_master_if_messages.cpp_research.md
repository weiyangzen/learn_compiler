# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_if_messages.cpp

Source group: `group-005898-8b8437db78ed`
Grouped report: `Docs/researches/groups/group-005898-8b8437db78ed_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_if_messages.cpp`
- Purpose: diagnostics for `if(...)` on `parallel master`, including directive-name modifiers.
- Important symbols: `foobool`, helper `xxx`, template `tmain<T,S>`, forward `S1`, and `main`.
- Configuration: runs against both OpenMP 4.5 and newer default semantics, under `-fopenmp` and `-fopenmp-simd`.
- Dependencies/integration: checks generic `if` parsing, duplicate-clause rules, type-name rejection, ordinary expression acceptance, and `if(parallel: ...)` modifier handling while rejecting invalid modifiers like `for`.
- Risks: clause-combination diagnostics depend on modifier bookkeeping order.
- Study notes: this file makes clear that `parallel master` accepts only the `parallel` name modifier; once that appears, further plain or `parallel:` `if` clauses are rejected.
