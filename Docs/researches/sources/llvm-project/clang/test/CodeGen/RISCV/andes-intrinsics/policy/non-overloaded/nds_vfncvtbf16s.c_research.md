# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/non-overloaded/nds_vfncvtbf16s.c

Source group: `group-005176-c918c49016d9`
Grouped report: `Docs/researches/groups/group-005176-c918c49016d9_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/non-overloaded/nds_vfncvtbf16s.c`
Purpose: policy-aware narrowing conversion coverage for `__riscv_nds_vfncvt_bf16_s_*_tu` and RM+TU variants. Important symbols/config: unlike non-policy conversion, the passthrough operand is an explicit destination `vd` rather than poison; CHECKs still use `@llvm.riscv.nds.vfncvt.bf16.s.*`, default RM is `7`, explicit `RNE` is `0`, and only `tu` policy is shown. Dependencies/integration: validates that policy suffixes on conversion builtins affect the passthrough source vector passed to LLVM. Risks/study notes: the important semantic/codegen distinction is “policy variant requires explicit old destination value,” which materially changes the generated call signature.
