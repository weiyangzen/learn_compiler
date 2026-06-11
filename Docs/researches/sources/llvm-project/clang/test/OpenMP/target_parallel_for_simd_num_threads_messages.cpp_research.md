# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_num_threads_messages.cpp

Source group: `group-005935-7046df0a23c3`
Grouped report: `Docs/researches/groups/group-005935-7046df0a23c3_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_num_threads_messages.cpp`
Purpose: diagnostics for `num_threads(...)` on the combined directive.

Important symbols/configuration:
- Tests missing parens, duplicate clauses, non-integral expressions, undeclared/type names, negative values, and dependent template arguments.
- Template `tmain<T,S,N>` lets `N` trigger constant-value checks and instantiation notes.
- Valid positive integral forms are also included.

Dependencies/integration role:
- Covers expression typing and positivity checks for thread-count selection.
- Confirms `num_threads` remains legal on `target parallel for simd`.

Risks:
- One expectation in `main` uses a shortened error text fragment (`{{integral }}`), which is looser than most tests; that may hide small wording regressions.

Study notes:
- Straightforward file if you only need `num_threads` semantics without other clause noise.
