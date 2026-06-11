# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sme_streaming_only_sme_AND_sme2_AND_sme-tmop_AND_sme-f8f32.c

Source group: `group-006032-7078883b560c`
Grouped report: `Docs/researches/groups/group-006032-7078883b560c_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sme_streaming_only_sme_AND_sme2_AND_sme-tmop_AND_sme-f8f32.c`
This is the ZA32 FP8 tmop variant enabled by `+sme-f8f32`. The file checks `svtmopa_lane_za32_fpm` and `svtmopa_lane_za32_mf8_mf8_fpm` under the same plain/streaming/streaming-compatible split, with first argument `2` instead of `1`. Dependencies remain `arm_sme.h`, FP8 vector types, `fpm_t`, and streaming attributes. Integration role is to ensure the ZA width/feature-bit combination is recognized distinctly from the ZA16 case. Study note: the structure makes it easy to compare with the `mop4` FP8 tests; both focus on call gating more than semantics.
