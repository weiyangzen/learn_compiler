# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/non-overloaded/nds_vd4dotu.c

Source group: `group-005176-c918c49016d9`
Grouped report: `Docs/researches/groups/group-005176-c918c49016d9_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/non-overloaded/nds_vd4dotu.c`
Purpose: policy coverage for fully unsigned dot-product builtins `__riscv_nds_vd4dotu_vv_*_{tu,tum,tumu,mu}`. Important symbols/config: same policy immediate mapping, unsigned vector families throughout, and CHECKs for `@llvm.riscv.nds.vd4dotu` / `.mask`. Dependencies/integration: validates that policy suffix lowering composes correctly with the unsigned dot-product builtin family. Risks/study notes: compare with the signed and mixed-sign files to isolate whether a regression is policy-related or signedness-related.
