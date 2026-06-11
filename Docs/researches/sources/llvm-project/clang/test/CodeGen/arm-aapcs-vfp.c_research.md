# Research: sources/llvm-project/clang/test/CodeGen/arm-aapcs-vfp.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-aapcs-vfp.c`
Purpose: extensive ARM AAPCS-VFP ABI test for homogeneous aggregates, arrays, complex numbers, NEON multivectors, large/byval structs, and stack/GPR split edge cases, with AArch64 comparison points. Important symbols/config: `test_struct`, `test_array`, `test_complex*`, `test_big`, `test_neon`, `f33`, `test_vfp_stack_gpr_split_*`, and `arm_aapcs_vfpcc`; integration is frontend ABI lowering for hard-float ARM. Risks/study notes: homogeneous-aggregate classification and split rules are notoriously subtle, especially with padding, bitfields, and register exhaustion.
