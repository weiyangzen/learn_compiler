# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_rax1.c

Source group: `group-005153-a7704f76fd21`
Grouped report: `Docs/researches/groups/group-005153-a7704f76fd21_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_rax1.c`
- Purpose: tests the SHA3-related `svrax1_*` builtins for 64-bit signed and unsigned vectors.
- Important symbols/config: `RUN:` lines use `+sve +sve-sha3` and also an SME/SME2.1 configuration; `ATTR` expands to `__arm_streaming`, `__arm_streaming_compatible`, or empty depending on feature macros.
- Dependencies and lowering: both signed and unsigned wrappers lower to the same `llvm.aarch64.sve.rax1` intrinsic; `arm_sve.h` and feature macros are the only source-level dependencies.
- Integration role: ensures the builtin is callable in both SVE and SME streaming contexts and that frontend attributes do not interfere with intrinsic selection.
- Risks: feature gating is the main sensitivity here, especially around SME streaming attribute behavior; signed/unsigned type distinction does not produce different IR.
- Study notes: this file is narrower in scope than the others but important for ABI/mode coverage because of the streaming-mode annotations.
