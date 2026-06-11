# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-distribute-simd.c

Source group: `group-005019-3fcbed376be5`
Grouped report: `Docs/researches/groups/group-005019-3fcbed376be5_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-distribute-simd.c`
Purpose: validates the AST for `distribute simd` directives. Key node difference versus the combined parallel forms is `OMPDistributeSimdDirective` and the smaller implicit-capture surface: only `__context` is checked, not OpenMP runtime TID/bounds temporaries. Integration role: separates pure distribute+SIMD lowering from distribute+parallel scheduling. Risks/study notes: a good study file for seeing which implicit params come from parallel execution versus loop distribution itself.
