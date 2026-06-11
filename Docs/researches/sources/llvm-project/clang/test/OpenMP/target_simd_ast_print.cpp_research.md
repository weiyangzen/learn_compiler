# Research: sources/llvm-project/clang/test/OpenMP/target_simd_ast_print.cpp

Source group: `group-005941-128ad54c7481`
Grouped report: `Docs/researches/groups/group-005941-128ad54c7481_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_simd_ast_print.cpp`
Purpose: AST-print regression for `#pragma omp target simd` across OpenMP 4.5/5.0/5.1/5.2, in both `-fopenmp` and `-fopenmp-simd`, with direct parse and PCH replay. Important symbols are `S`, `S7`, `S8`, `tmain`, and `main`, which exercise clause printing for `private`, `linear`, `allocate`, `map`, `depend`, `defaultmap`, `safelen`, `simdlen`, `aligned`, `is_device_ptr`, version-gated `if(simd:)`, `uses_allocators`, `nontemporal`, `lastprivate(conditional:)`, and `order(reproducible:concurrent)`; integration role is canonical pretty-printing of parsed OpenMP ASTs, and the main risk is version-dependent syntax drift or qualified-name normalization changing `FileCheck` text unexpectedly.
