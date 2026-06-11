# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sme_streaming_only_sme_AND_sme2_AND_sme-mop4_AND_sme-f8f16.c

Source group: `group-006032-7078883b560c`
Grouped report: `Docs/researches/groups/group-006032-7078883b560c_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sme_streaming_only_sme_AND_sme2_AND_sme-mop4_AND_sme-f8f16.c`
This test targets FP8-to-ZA16 `mop4` accumulation forms requiring `+sme-f8f16`. Key dependencies are the FP8-specific types `svmfloat8_t`, `svmfloat8x2_t`, and `fpm_t`, with builtins such as `svmop4a_1x1_za16_mf8_mf8_fpm` and overloaded `svmop4a_za16_fpm`. The file only tests the `a` family, not `s`, and asserts the same streaming-only rule across plain, streaming, and streaming-compatible functions. Its integration role is to cover the extra `fpm_t` parameter path in Clang’s builtin signatures and gating logic. Risk: no checks here on `fpm_t` validity or FP8 conversion semantics, only call-context acceptance.
