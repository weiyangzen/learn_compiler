# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/non-overloaded/nds_vfwcvtsbf16.c

Source group: `group-005176-c918c49016d9`
Grouped report: `Docs/researches/groups/group-005176-c918c49016d9_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/non-overloaded/nds_vfwcvtsbf16.c`
Purpose: verifies widening bfloat16-to-float32 conversion `__riscv_nds_vfwcvt_s_bf16_*`. Important symbols/config: uses `+v +xandesvbfhcvt` rather than `+zve64x`, CHECKs `@llvm.riscv.nds.vfwcvt.s.bf16.*`, and passes poison as the passthrough operand with no mask or rounding-mode parameter in view. Dependencies/integration: tests the bf16 conversion builtin family from `<andes_vector.h>` and the expected widening LMUL relationship from `vbfloat16*` sources to `vfloat32*` results. Risks/study notes: notable here is the absence of RM/policy variants and the need to preserve the exact widened vector shape in the intrinsic mangling.
