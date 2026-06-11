# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sve_feature_dependent_sve_AND_sve-bitperm___sme_AND_ssve-bitperm.c

Source group: `group-006035-d6cb587de9ed`
Grouped report: `Docs/researches/groups/group-006035-d6cb587de9ed_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sve_feature_dependent_sve_AND_sve-bitperm___sme_AND_ssve-bitperm.c`
- Purpose: checks bit-permutation intrinsics that are valid in non-streaming code with `sve+sve-bitperm`, valid in streaming code with `sme+ssve-bitperm`, and ambiguous/erroring in `__arm_streaming_compatible` unless both sides are enabled.
- Important symbols/config: `svbdep*`, `svbext*`, and `svbgrp*` over `u8/u16/u32/u64`, with scalar and vector overloads plus `_n_` and typed suffixes. This file uses both `guard-error` and `streaming-guard-error`, making it a two-direction gate test.
- Dependencies: `arm_sve.h`, scalar/vector unsigned integer types, AArch64 target support, and three `RUN:` modes: non-streaming-only features, streaming-only features, and the combined clean case.
- Integration role: validates that Clang distinguishes “non-streaming-only” vs. “streaming-only” builtin availability for the same spelling family, which is more subtle than the previous files where streaming simply extends support.
- Risks/study notes: `test_streaming_compatible` is the key section; it proves that compatibility mode can reject the same call from both directions depending on which feature family is missing. This is a good reference for mixed SVE/SSVE feature semantics.
