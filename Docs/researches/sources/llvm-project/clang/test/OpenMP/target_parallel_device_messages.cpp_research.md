# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_device_messages.cpp

Source group: `group-005932-d6c141bab028`
Grouped report: `Docs/researches/groups/group-005932-d6c141bab028_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_device_messages.cpp`
- Purpose: diagnostics test for the `device(...)` clause on `target parallel`.
- Important symbols/configuration: OpenMP 5.2 only, macOS triple, both `-fopenmp` and `-fopenmp-simd`; cases cover missing parentheses, non-integral expressions, duplicate clauses, incomplete type names, and allowed sentinel values `omp_invalid_device` (`-2`) and `omp_initial_device` (`-1`).
- Dependencies: parser/sema only; uses simple locals `argc`, `argv`, `k`, and forward declaration `S1`.
- Integration role: documents Clang’s accepted device-number semantics and error wording for invalid expressions and duplicate clauses.
- Risks/study notes: narrow file but important for front-end conformance; the explicit acceptance of `-1`/`-2` is the main semantic detail to retain.
