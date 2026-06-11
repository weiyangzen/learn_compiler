# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sme_streaming_only_sme_AND_sme2_AND_sme-mop4.c

Source group: `group-006032-7078883b560c`
Grouped report: `Docs/researches/groups/group-006032-7078883b560c_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sme_streaming_only_sme_AND_sme2_AND_sme-mop4.c`
This file exercises SME2 `mop4` accumulation/subtraction builtins guarded by `sme,sme2,sme-mop4` and requiring ZA state. It includes broad type coverage across `bf16`, `f16`, `f32`, `s8/u8`, and `s16/u16`, with both explicit spellings like `svmop4a_1x2_za32_f16_f16` and overloaded forms like `svmop4a_za32(...)` and `svmop4s_za32(...)`. The three test functions follow the same pattern: non-streaming and streaming-compatible contexts must emit `streaming-guard-error`, and streaming context must compile cleanly. Dependencies are entirely `arm_sme.h` type/builtin declarations plus Clang’s `-verify` comments. Study note: this is a matrix test for overload dispatch and streaming gating, not numerical semantics or lane-index validation.
