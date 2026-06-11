# Research: sources/llvm-project/clang/test/OpenMP/metadirective_ast_print.c

Source group: `group-005882-187eb2fa08b6`
Grouped report: `Docs/researches/groups/group-005882-187eb2fa08b6_research.md`

## `sources/llvm-project/clang/test/OpenMP/metadirective_ast_print.c`
- Purpose: AST-print/unparsing test for `omp metadirective`, including OpenMP 5.2 `otherwise()` spelling, older `default()`, GPU-vs-host resolution, user conditions, implementation extensions, and nested directives.
- Important symbols/config: dense `RUN:` matrix over host (`x86_64`) and GPU-like triples (`amdgcn`, `spirv64`), with and without `-fopenmp-simd`, and with `-fopenmp-version=52 -DOMP52`. `foo1` covers `otherwise`, `foo2` covers `default`; `FileCheck` asserts the printed resolved directive (`parallel`, `parallel for`, `teams distribute parallel for`, or elided `nothing`).
- Dependencies/integration/risk: depends on target triple traits, OpenMP version gates, and AST printer canonicalization. Strong integration test for metadirective selection semantics; brittle if printer formatting or default-selection policy changes.
