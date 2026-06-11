# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_zero.c

Source group: `group-005115-888420f3aefd`
Grouped report: `Docs/researches/groups/group-005115-888420f3aefd_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_zero.c`
- Purpose: checks lowering of SME zeroing intrinsics for ZA state.
- Important symbols/configuration: functions `test_svzero_mask_za*` call `svzero_mask_za` with literal masks `0`, `176`, and `255`; `test_svzero_za` uses `svzero_za()` and is marked `__arm_out("za")`, while masked forms use `__arm_inout("za")`.
- Dependencies: `<arm_sme.h>` and LLVM intrinsic `llvm.aarch64.sme.zero(i32)`.
- Integration role: verifies that both partial-mask and full-ZA zeroing are emitted as the same backend intrinsic with the expected immediate mask, in both C and C++.
- Risks: only constant-mask cases are covered; no negative tests or interaction with optimization/flow control.
- Study notes: `svzero_za()` is expected to lower to mask `255`, making this file a compact reference for the full-ZA encoding.
