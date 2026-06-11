# Research: sources/llvm-project/clang/test/CodeGen/fp-matrix-pragma.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/fp-matrix-pragma.c`
Purpose: tests that `#pragma clang fp` flags are attached to matrix extension operations. Important symbols are matrix typedefs `fx2x2_t`/`ix2x2_t` and functions `fp_matrix_contract`, `fp_matrix_reassoc`, `fp_matrix_ops`, `fp_matrix_compound_ops`, `int_matrix_ops`; `FileCheck` expects `@llvm.matrix.multiply` plus `contract`/`reassoc` flags only for floating-point cases. Dependencies are `-fenable-matrix`, LLVM matrix intrinsics, and pragma handling in C mode. Integration role is extending scalar FP-option semantics into matrix lowering; risk is accidentally tagging integer matrix ops or dropping flags on compound-assignment lowering.
