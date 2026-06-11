# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/overloaded/nds_vfwcvtsbf16.c

Source group: `group-005176-c918c49016d9`
Grouped report: `Docs/researches/groups/group-005176-c918c49016d9_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/overloaded/nds_vfwcvtsbf16.c`
Purpose: overloaded API coverage for widening bf16-to-f32 conversion `__riscv_nds_vfwcvt_s`. Important symbols/config: CHECKs hit `@llvm.riscv.nds.vfwcvt.s.bf16.*`, the file uses `+v +xandesvbfhcvt`, and there are only unmasked/non-RM forms visible. Dependencies/integration: validates that `<andes_vector.h>` overload resolution on bf16 source types chooses the widening conversion builtin. Risks/study notes: useful as the widening complement to overloaded `vfncvt_bf16`; the pair shows directionality is encoded in the chosen overloaded function name, not just types.
