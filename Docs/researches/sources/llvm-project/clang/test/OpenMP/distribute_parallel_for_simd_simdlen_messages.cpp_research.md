# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_simdlen_messages.cpp

Source group: `group-005863-e8440cdcb045`
Grouped report: `Docs/researches/groups/group-005863-e8440cdcb045_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_simdlen_messages.cpp`
- Purpose: diagnostic coverage for the `simdlen` clause on `distribute parallel for simd`.
- Important configuration: runs under `-fopenmp` and `-fopenmp-simd` in multiple C++ modes; no OpenMP-version split.
- Important symbols: `tmain<T,S,N,ST>` and `main`; `foobool` and forward-declared `S1` are used to build invalid expressions and name lookup failures.
- Coverage: missing parentheses, empty clause, non-ICE expressions, non-positive values, duplicate `simdlen` clauses, invalid identifiers/types, assignment expressions with language-mode-dependent diagnostics, accepted literal `4`, and malformed pragmas that no longer guard a `for`.
- Integration role: parallels the `safelen` tests but specifically verifies `simdlen` semantics and parser recovery on the combined directive.
- Risks: exact wording for ICE diagnostics and template-dependent positivity checking can shift; the malformed nested `simdlen(simdlen(...` case also depends on recovery strategy.
- Study notes: compare directly with the `safelen` file; structure is intentionally nearly identical so clause-specific behavior stands out.
