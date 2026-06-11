# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sve_non_streaming_only_sve_AND_sve-sm4.c

Source group: `group-006038-0e31ed199ff7`
Grouped report: `Docs/researches/groups/group-006038-0e31ed199ff7_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sve_non_streaming_only_sve_AND_sve-sm4.c`
- Purpose: non-streaming-only test for SVE SM4 crypto intrinsics.
- Key configuration: `%clang_cc1 ... -target-feature +sme -target-feature +sve -target-feature +sve-sm4 -verify=guard`; properties `guard="sve,sve-sm4"`.
- Important symbols: `svsm4e`, `svsm4e_u32`, `svsm4ekey`, `svsm4ekey_u32`, all on `svuint32_t`.
- Dependencies: `<arm_sve.h>` and the AArch64 target registration requirement.
- Integration role: ensures crypto-oriented SVE builtins follow the same streaming prohibition as matrix and data-movement families.
- Risks / study notes: diagnostic-only coverage; explicit `_u32` aliases show the test generator checks both overloaded and typed forms systematically.
