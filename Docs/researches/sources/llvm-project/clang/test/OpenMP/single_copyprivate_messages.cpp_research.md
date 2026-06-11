# Research: sources/llvm-project/clang/test/OpenMP/single_copyprivate_messages.cpp

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/single_copyprivate_messages.cpp`
Negative semantic test for `#pragma omp single copyprivate`, exercised under both `-fopenmp` and `-fopenmp-simd`. Key symbols are the helper classes `S2`/`S3`/`S4`/`S5`, threadprivate globals `h/k/l/m`, and templated `tmain`, all chosen to trigger parsing errors, non-variable operands, visibility/assignment failures, and enclosing-context rules. It depends on Clang’s `-verify` diagnostics and OpenMP data-sharing analysis; integration-wise it guards front-end Sema for `copyprivate`, including `nowait` incompatibility and duplicate-clause handling. Main risk area is diagnostic drift when copyability, threadprivate lookup, or nesting rules change; study the class access control cases and the “must be threadprivate or private in the enclosing context” coverage.
