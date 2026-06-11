# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/non-overloaded/nds_vfncvtbf16s.c

Source group: `group-005176-c918c49016d9`
Grouped report: `Docs/researches/groups/group-005176-c918c49016d9_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/non-overloaded/nds_vfncvtbf16s.c`
Purpose: verifies narrowing float-to-bfloat16 conversion builtins `__riscv_nds_vfncvt_bf16_s_*` and explicit-rounding `*_rm`. Important symbols/config: `+xandesvbfhcvt`, calls to `@llvm.riscv.nds.vfncvt.bf16.s.*`, poison passthrough operand, default rounding immediate `7`, and explicit `__RISCV_FRM_RNE` mapping to immediate `0`. Dependencies/integration: depends on `<andes_vector.h>` exposing `vbfloat16*` and `vfloat32*` types and on Clang encoding the rounding-mode operand into the LLVM intrinsic call. Risks/study notes: the core study point is that non-policy conversion uses poison passthrough rather than an explicit destination vector, and LMUL halves when converting `f32` to `bf16`.
