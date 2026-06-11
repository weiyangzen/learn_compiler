# Research: sources/llvm-project/clang/test/AST/ByteCode/neon.c

Source group: `group-005013-09aa7614c4ef`
Grouped report: `Docs/researches/groups/group-005013-09aa7614c4ef_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/neon.c`
- Purpose: crash/regression test for AArch64 NEON builtin handling with non-primitive vector element types during bytecode-enabled compilation to LLVM IR. It is gated by `REQUIRES: aarch64-registered-target`.
- Important symbols are typedefs for `__mfp8`, `__bf16`, vector aliases `mfloat8x8_t` / `bfloat16x8_t`, and the wrapper `vcvt1_bf16_mf8_fpm` around `__builtin_neon_vcvt1_bf16_mf8_fpm`. Integration role is frontend/builtin robustness rather than constexpr semantics; risk is crashes or bad lowering for new architectural element types.
