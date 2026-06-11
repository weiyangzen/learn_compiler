# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_vdot.c

Source group: `group-005119-10c5050d2673`
Grouped report: `Docs/researches/groups/group-005119-10c5050d2673_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_vdot.c`
Purpose: verifies ZA-accumulating vector dot-product lane intrinsics for SME2.

Important symbols/config:
- Requires `+sme +sme2 +sme-i16i64 +sme-f64f64`.
- Uses `__arm_streaming __arm_inout("za")` and overloaded/non-overloaded `SVE_ACLE_FUNC`.
- Visible families:
  - `svvdot_lane_za32` for bf16/f16/s16/u16 and `s8/u8`.
  - `svvdot_lane_za64` for `s16/u16`.
  - mixed-sign variants `svsuvdot_lane_za32` and `svusvdot_lane_za32`.
- IR maps to `fvdot`, `svdot`, `uvdot`, `suvdot`, and `usvdot` ZA intrinsics with fixed lane immediates.

Dependencies/integration role:
- Covers type-based dispatch among floating, signed, unsigned, and mixed-sign dot-product intrinsics.
- Confirms correct ZA slice-base plumbing and tuple packing for `vg1x2`/`vg1x4`.

Risks/study notes:
- Lane immediates differ by element family (`3` vs `1`), so this file also guards immediate encoding expectations.
- No runtime-result checking; it is purely a frontend-to-IR contract test.
