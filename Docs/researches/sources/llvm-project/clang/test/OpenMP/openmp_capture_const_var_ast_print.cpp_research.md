# Research: sources/llvm-project/clang/test/OpenMP/openmp_capture_const_var_ast_print.cpp

Source group: `group-005892-9be7ac88ad59`
Grouped report: `Docs/researches/groups/group-005892-9be7ac88ad59_research.md`

## `sources/llvm-project/clang/test/OpenMP/openmp_capture_const_var_ast_print.cpp`
- Purpose: AST-print regression ensuring const object method calls used in collapsed OpenMP loop bounds print correctly before and after PCH.
- Key configuration: both `-fopenmp` and `-fopenmp-simd`, with direct compile and PCH replay.
- Important symbols: `vector::at(int) const`, template `test`, and `#pragma omp parallel for collapse(2)` using `begin_vec.at(...)` in loop initializers.
- Dependencies/integration: checks AST serialization/printing for captured const expressions inside OpenMP canonical loop form.
- Risks/study notes: important for source-to-source tooling and AST round-tripping, not runtime behavior.
