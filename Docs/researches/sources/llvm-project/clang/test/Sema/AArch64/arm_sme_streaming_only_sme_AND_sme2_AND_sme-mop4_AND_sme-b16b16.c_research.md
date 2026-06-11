# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sme_streaming_only_sme_AND_sme2_AND_sme-mop4_AND_sme-b16b16.c

Source group: `group-006032-7078883b560c`
Grouped report: `Docs/researches/groups/group-006032-7078883b560c_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sme_streaming_only_sme_AND_sme2_AND_sme-mop4_AND_sme-b16b16.c`
A reduced `mop4` test specialized to `+sme-b16b16`, covering only BF16 ZA16 variants. The key builtins are `svmop4a_*_za16_bf16_bf16`, `svmop4s_*_za16_bf16_bf16`, and overloaded `svmop4a_za16`/`svmop4s_za16`, all expected to require a streaming function. Configuration is explicit in the `RUN` line: `+sme +sme-b16b16 +sme-mop4 +sme2 +sve`; `REQUIRES: aarch64-registered-target` keeps it target-local. Integration-wise this isolates the extra feature bit needed for BF16 16-bit accumulators. Risk is that only the happy-path signature set is sampled; no negative tests cover missing `sme-b16b16` or mismatched operand types.
