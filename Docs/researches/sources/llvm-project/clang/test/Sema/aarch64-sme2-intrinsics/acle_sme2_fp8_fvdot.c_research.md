# Research: sources/llvm-project/clang/test/Sema/aarch64-sme2-intrinsics/acle_sme2_fp8_fvdot.c

Source group: `group-006043-630661faf3ea`
Grouped report: `Docs/researches/groups/group-006043-630661faf3ea_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sme2-intrinsics/acle_sme2_fp8_fvdot.c`
Purpose: checks feature gating and immediate validation for vector FP8 dot-product variants `svvdot*`.

Important symbols/configuration: `test_features` calls `svvdot_lane_za16_mf8_vg1x2_fpm`, `svvdotb_lane_za32_mf8_vg1x4_fpm`, and `svvdott_lane_za32_mf8_vg1x4_fpm`, expecting `sme-f8f16` or `sme-f8f32`. `test_imm` validates `[0,7]` for ZA16 lanes and `[0,3]` for ZA32 bottom/top variants.

Dependencies/integration: same header and target setup as the previous FP8 file. It complements scalar-dot coverage with vector-dot specific spellings.

Risks/study notes: bottom/top ZA32 forms share the same lane range, which is worth remembering when studying the API surface.
