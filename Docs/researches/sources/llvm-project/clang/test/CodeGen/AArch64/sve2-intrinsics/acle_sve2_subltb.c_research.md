# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_subltb.c

Source group: `group-005156-e4d3e04e2c6b`
Grouped report: `Docs/researches/groups/group-005156-e4d3e04e2c6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_subltb.c`
- Purpose/config: Tests signed `svsubltb` widening subtract-long lowering under `+sve +sve2`, again across C/C++ and overloaded spellings.
- Important symbols/deps: `svsubltb_s16/s32/s64` and `_n_` scalar forms come from `<arm_sve.h>` via `SVE_ACLE_FUNC`; expected IR uses `llvm.aarch64.sve.ssubltb.*`.
- Integration/risk/study notes: This file is a narrow regression surface for the `subltb` spelling only, separating it from `sublt`/`sublbt` opcode selection. No unsigned or predicated variants are covered here.
