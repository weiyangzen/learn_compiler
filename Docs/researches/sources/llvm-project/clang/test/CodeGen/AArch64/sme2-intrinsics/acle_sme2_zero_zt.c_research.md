# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_zero_zt.c

Source group: `group-005120-0f651f0c2ccc`
Grouped report: `Docs/researches/groups/group-005120-0f651f0c2ccc_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_zero_zt.c`
Purpose: Minimal regression test for `svzero_zt(0)` lowering to the ZT-zeroing LLVM intrinsic.

Important symbols/configuration: Includes `<arm_sme.h>`, uses `__arm_streaming_compatible` plus `__arm_out("zt0")`, and checks a single call to `llvm.aarch64.sme.zero.zt(i32 0)` in both C and C++ modes.

Dependencies/integration: Confirms the frontend exposes the zeroing builtin and emits the correct side-effecting intrinsic for ZT state without requiring overloaded-form macro handling.

Risks: Coverage is intentionally narrow: only ZT0 is tested, and only the zero intrinsic shape is asserted. It is a smoke test, not a matrix.

Study notes: This is the simplest reference in the subset for how ZT stateful operations appear in IR: no vector operands, just the target-state selector immediate.
