# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sme_streaming_only_sme_AND_sme2_AND_sme-tmop_AND_sme-f8f16.c

Source group: `group-006032-7078883b560c`
Grouped report: `Docs/researches/groups/group-006032-7078883b560c_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sme_streaming_only_sme_AND_sme2_AND_sme-tmop_AND_sme-f8f16.c`
This file validates FP8 tmop ZA16 builtins that include an `fpm_t` argument and require `+sme-f8f16`. The two visible entry points are overloaded `svtmopa_lane_za16_fpm` and typed `svtmopa_lane_za16_mf8_mf8_fpm`, both using `svmfloat8x2_t`, `svmfloat8_t`, and a `svuint8_t` lane vector. As with the rest of the streaming-only suite, only `test_streaming()` should compile cleanly. Integration role is niche but important: it covers the combined presence of tmop, FP8, and auxiliary FP mode state. Risk is that only positive signature matching is tested; no misuse of `fpm_t` or lane operand kinds is explored.
