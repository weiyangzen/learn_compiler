# Research: sources/llvm-project/clang/test/OpenMP/target_teams_is_device_ptr_ast_print.cpp

Source group: `group-005975-2a2004e356fd`
Grouped report: `Docs/researches/groups/group-005975-2a2004e356fd_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_is_device_ptr_ast_print.cpp`
Purpose: AST-print regression for `#pragma omp target teams is_device_ptr(...)`, ensuring Clang prints normalized clause operands correctly after semantic analysis, including member expressions and template instantiations.

Important symbols/configuration: `SA::func`, template `tmain<T>`, and `main`. Data shapes include pointers, pointer references, arrays, array references, member arrays, and member references: `k`, `z`, `aa`, `raa`, `g`, `rg`, `da`, plus template-local `h`/`rh`. FileCheck validates the pretty-printed form, e.g. member accesses become `this->k`, `this->aa`, `this->g`, and reference initializers are printed explicitly.

Dependencies: Clang AST printer and PCH handling; RUN lines test both `-fopenmp` and `-fopenmp-simd`. There is no runtime or IR checking here.

Integration role: verifies AST canonicalization/printing for accepted `is_device_ptr` operands across class members and template substitutions. The `CHECK` blocks for `template<> int tmain<int>(...)` and `template<> int *tmain<int *>(...)` confirm that the printer emits specialized types accurately.

Risks: AST-print tests are sensitive to formatting changes, spacing, and printer policy changes. The file includes many unrelated declarations (`SB`, `SC`, `SD`, `S2`-`S5`, threadprivate `h`) that provide type context but are mostly unused by the printed checks, so broad printer changes can create noisy churn.

Study notes: the test shows which operand categories are accepted by `is_device_ptr`: pointer variables, references to pointers, arrays, and references to arrays, including member versions. It is also a good reference for how Clang rewrites member-dependent operands to explicit `this->...` in printed pragmas.
