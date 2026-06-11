# Research: sources/llvm-project/clang/test/CodeGen/builtin_Float16.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin_Float16.c`
Cross-target test for `_Float16` constant-producing builtins: `huge_valf16`, `inff16`, `nanf16`, and `nansf16`. It validates that Clang materializes half-precision infinities and quiet/signaling NaNs consistently on x86 with AVX512FP16, SPIR, ARMv7, and AArch64.
