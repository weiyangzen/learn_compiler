# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sme_streaming_only_sme_AND_sme2_AND_sme-tmop_AND_sme-f16f16.c

Source group: `group-006032-7078883b560c`
Grouped report: `Docs/researches/groups/group-006032-7078883b560c_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sme_streaming_only_sme_AND_sme2_AND_sme-tmop_AND_sme-f16f16.c`
This is the FP16 ZA16 tmop counterpart to the BF16 file. Important symbols are `svtmopa_lane_za16` and `svtmopa_lane_za16_f16_f16`, driven by `svfloat16x2_t`, `svfloat16_t`, and `svuint8_t`. The compile model is identical: reject in plain and streaming-compatible functions, accept in `__arm_streaming`. Integration role is to ensure Clang ties these entry points to `+sme-f16f16` and streaming context simultaneously. Study note: because both overloaded and typed forms are present, this also lightly checks overload routing.
