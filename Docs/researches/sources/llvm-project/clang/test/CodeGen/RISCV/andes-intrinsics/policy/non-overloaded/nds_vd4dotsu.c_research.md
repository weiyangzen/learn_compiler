# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/non-overloaded/nds_vd4dotsu.c

Source group: `group-005176-c918c49016d9`
Grouped report: `Docs/researches/groups/group-005176-c918c49016d9_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/non-overloaded/nds_vd4dotsu.c`
Purpose: policy-matrix coverage for mixed signed/unsigned dot-product builtins `__riscv_nds_vd4dotsu_vv_*_{tu,tum,tumu,mu}`. Important symbols/config: identical policy-immediate mapping to the signed file (`2/0/1`), but CHECKs target `@llvm.riscv.nds.vd4dotsu` and operand signedness is asymmetric. Dependencies/integration: combines policy encoding validation with mixed-sign builtin selection. Risks/study notes: this file is valuable because it tests two axes at once, so regressions can come either from wrong policy immediate or wrong mixed-sign intrinsic selection.
