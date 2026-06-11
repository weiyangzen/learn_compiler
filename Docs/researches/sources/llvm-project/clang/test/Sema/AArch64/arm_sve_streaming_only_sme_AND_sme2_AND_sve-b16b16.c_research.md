# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sve_streaming_only_sme_AND_sme2_AND_sve-b16b16.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sve_streaming_only_sme_AND_sme2_AND_sve-b16b16.c`
Purpose: same streaming-guard pattern, but for `+sve-b16b16` BF16 tuple operations. Important symbols are `svclamp`, `svmax`, `svmaxnm`, `svmin`, `svminnm` and their `_single_`, `_bf16_x2`, `_bf16_x4` variants over `svbfloat16x2_t/x4_t`. Role: checks that these SME/SME2/SVE-B16B16 builtins are truly streaming-only; study note: the interesting dimension is not arithmetic correctness but attribute-gated availability.
