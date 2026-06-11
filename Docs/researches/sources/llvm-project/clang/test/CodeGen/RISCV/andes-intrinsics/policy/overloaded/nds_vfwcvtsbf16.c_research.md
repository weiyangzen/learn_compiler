# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/overloaded/nds_vfwcvtsbf16.c

Source group: `group-005177-d6252bc780cd`
Grouped report: `Docs/researches/groups/group-005177-d6252bc780cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/overloaded/nds_vfwcvtsbf16.c`
Purpose: overloaded BF16-to-F32 widening conversion coverage, checking `__riscv_nds_vfwcvt_s_tu` lowers to `llvm.riscv.nds.vfwcvt.s.bf16.*`. It uses the same `+xandesvbfhcvt` feature gate as the non-overloaded file and relies on type-driven overload resolution instead of explicit type-coded function names. Important symbols are the overloaded API, widening type pairs, and the destination/source LMUL correspondence encoded in function signatures. Integration role: validates the short-form overloaded public API for Andes BF16 widening conversion. Risks/study notes: only `_tu` coverage is present, so this file is narrowly about overload selection and type lowering, not policy behavior.
