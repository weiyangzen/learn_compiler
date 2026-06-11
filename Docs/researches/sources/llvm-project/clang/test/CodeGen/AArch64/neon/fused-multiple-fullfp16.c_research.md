# Research: sources/llvm-project/clang/test/CodeGen/AArch64/neon/fused-multiple-fullfp16.c

Source group: `group-005110-a28f7d86d890`
Grouped report: `Docs/researches/groups/group-005110-a28f7d86d890_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/neon/fused-multiple-fullfp16.c`
- Purpose: focused test for the full-FP16 vector fused multiply-accumulate wrapper `vfmaq_f16`.
- Configuration: `+fullfp16`; checks run on direct LLVM, LLVM-from-CIR, and CIR text.
- Important symbols: single function `test_vfmaq_f16`; expected LLVM pattern is bitcast normalization around a final `llvm.fma.v8f16` call.
- Dependencies: `<arm_neon.h>` and the wrapper path through the builtin noted in comments (`BI__builtin_neon_vfmaq_v`).
- Integration role: isolates one vector full-FP16 wrapper that lowers through a more complex builtin path than the scalar `fullfp16.c` cases.
- Risks: only one intrinsic is covered, so it is a targeted regression test rather than broad feature coverage; bitcast-heavy checks are exact and fragile.
- Study notes: use this file alongside `fullfp16.c` to compare scalar FP16 intrinsic lowering with vector fused-accumulate lowering through NEON wrappers.
