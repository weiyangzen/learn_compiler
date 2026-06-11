# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_safelen_messages.cpp

Source group: `group-005905-b293c461b053`
Grouped report: `Docs/researches/groups/group-005905-b293c461b053_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_safelen_messages.cpp`
- Purpose: diagnostics test for the `safelen` clause on `parallel master taskloop simd`.
- Important symbols/configuration: template `tmain<T,S,N,ST>` and `main` feed valid and invalid expressions into `safelen`, including non-constant expressions, negative/zero values, duplicate clauses, type names, assignments, and malformed parentheses.
- Dependencies: parser/sema only, built under C++98/C++11 and both OpenMP modes. Expected diagnostics differ slightly for old vs newer language rules around constant expressions.
- Integration role: checks that `safelen` requires a strictly positive integral constant expression and that the combined directive enforces at most one such clause.
- Risks: some test lines intentionally trigger cascaded parser and semantic errors; those are sensitive to recovery behavior. The nested malformed pragma near the end also couples clause parsing to “must be a for loop” follow-on diagnostics.
- Study notes: compare this file with the `simdlen` twin; most structure is identical, so the value is in confirming that Clang keeps the two clauses semantically parallel.
