# Research: sources/llvm-project/clang/test/OpenMP/parallel_for_simd_num_threads_messages.cpp

Source group: `group-005896-29b371248849`
Grouped report: `Docs/researches/groups/group-005896-29b371248849_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_for_simd_num_threads_messages.cpp`
- Purpose: diagnostics for `num_threads(...)` on `parallel for simd`.
- Important symbols: template `tmain<T,S,N>` and `main` exercise missing parens, non-integral expressions, duplicates, non-positive constants, dependent template arguments, and malformed nested pragma text.
- Configuration: simple `-verify` runs under both OpenMP modes.
- Dependencies/integration: covers parser and sema checks for integral, strictly positive thread-count expressions on a combined directive.
- Risks: duplicate-clause and recovery diagnostics are sensitive to parser changes; template-instantiation notes are part of the contract here.
- Study notes: demonstrates that `num_threads` remains valid on the combined directive even in simd-only mode, but is still semantically constrained to integral positive counts.
