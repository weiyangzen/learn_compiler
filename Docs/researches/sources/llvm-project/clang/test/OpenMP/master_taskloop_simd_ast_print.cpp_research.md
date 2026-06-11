# Research: sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_ast_print.cpp

Source group: `group-005880-bfcd4f7292d4`
Grouped report: `Docs/researches/groups/group-005880-bfcd4f7292d4_research.md`

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_ast_print.cpp`
- Purpose: AST-print fidelity test for `master taskloop simd` pragmas, including OpenMP 5.0 vs 5.1 spelling differences.
- Important symbols/configuration: template `tmain` and `main` combine many clauses (`allocate`, `if(taskloop:...)`, `default`, `untied`, `priority`, `safelen`, `linear`, `aligned`, `grainsize`, `reduction`, `in_reduction`, `collapse`, `num_tasks`, `nontemporal`, `order`). `FileCheck` asserts exact reprinted pragma text, with `OMP50` using `order(concurrent)` and `OMP51` using `order(unconstrained:concurrent)`.
- Dependencies/integration role: guards AST pretty-printing rather than Sema/codegen, useful for tooling and serialization stability. Study notes/risk: printer formatting and clause-order normalization are intentionally locked down here.
