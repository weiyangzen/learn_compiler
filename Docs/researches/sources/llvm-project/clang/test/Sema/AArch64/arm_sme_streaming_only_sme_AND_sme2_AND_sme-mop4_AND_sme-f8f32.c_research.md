# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sme_streaming_only_sme_AND_sme2_AND_sme-mop4_AND_sme-f8f32.c

Source group: `group-006032-7078883b560c`
Grouped report: `Docs/researches/groups/group-006032-7078883b560c_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sme_streaming_only_sme_AND_sme2_AND_sme-mop4_AND_sme-f8f32.c`
This is the ZA32 FP8 variant of the prior file, enabled by `+sme-f8f32`. It uses the same `svmfloat8*` and `fpm_t` dependencies but switches to `za32` builtins like `svmop4a_1x2_za32_mf8_mf8_fpm` and `svmop4a_za32_fpm`. The three-function layout again separates rejected non-streaming/streaming-compatible contexts from accepted streaming context. Integration-wise it complements the ZA16 FP8 coverage so Clang’s feature map distinguishes `f8f16` from `f8f32`. Study note: the constant first argument `2` appears to encode ZA slice/group selection, but this file does not test its bounds.
