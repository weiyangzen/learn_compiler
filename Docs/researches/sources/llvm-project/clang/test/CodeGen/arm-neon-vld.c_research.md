# Research: sources/llvm-project/clang/test/CodeGen/arm-neon-vld.c

Source group: `group-005747-99b3e2506664`
Grouped report: `Docs/researches/groups/group-005747-99b3e2506664_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-neon-vld.c`
- Purpose: Clang CodeGen regression test for ARM/AArch64 NEON load intrinsics declared in `arm_neon.h`, especially aggregate-returning `vld1[_q]_*_x{2,3,4}` and replicate-load `vld{2,3,4}[_q]_dup_*` builtins.

- Test configuration:
  - Two `RUN:` pipelines compile to LLVM IR with `%clang_cc1`, run `opt -passes=mem2reg`, then verify with `FileCheck`.
  - Targets are `arm64-none-linux-gnu` with `+neon`, and `armv8-none-linux-gnueabi` with `+neon +fp16`.
  - `REQUIRES: aarch64-registered-target || arm-registered-target` gates the file on backend availability.
  - Dual prefixes `CHECK-A64` and `CHECK-A32` encode ABI/codegen differences between AArch64 and 32-bit ARM.

- Important symbols and patterns:
  - `test_vld1[_q]_*_x{2,3,4}` cover scalar families `f16`, `f32`, `p8`, `p16`, signed/unsigned `8/16/32/64`.
  - Expected lowering is to LLVM target intrinsics such as `llvm.aarch64.neon.ld1x{2,3,4}...` or `llvm.arm.neon.vld1x{2,3,4}...`.
  - `test_vld{2,3,4}[_q]_dup_*` cover duplicated structure loads, lowering to AArch64 `ld{2,3,4}r` intrinsics and ARM `vld{2,3,4}dup` intrinsics.
  - ARM `vld*dup` checks include the lane element size immediate (`1`, `2`, `4`, `8`), which is an ABI-relevant detail.
  - Aggregate temporaries are materialized as NEON tuple structs like `%struct.float16x8x4_t`, then copied with `llvm.memcpy`; 64-bit vector tuples use `align 8`, 128-bit tuples usually `align 16` on AArch64, while A32 often accepts `align 8`.

- ABI and codegen behavior under test:
  - AArch64 paths generally return tuple structs by value after loading from a local `RETVAL`.
  - A32 paths generally use an `sret` out-parameter (`ptr ... sret(...)`) and return `void`.
  - `f16` checks intentionally allow `half|i16`, reflecting that AArch64 can model FP16 directly while A32 codegen may expose it as integer lanes.

- Dependencies:
  - Source dependency is only `<arm_neon.h>`, but semantically it depends on Clang’s NEON builtin definitions and LLVM ARM/AArch64 intrinsic names/signatures.
  - The file also depends on stable IR shape after `mem2reg`; many checks assert allocas, stores, and `memcpy`.

- Integration role:
  - Acts as a frontend-to-LLVM contract test for NEON builtin lowering and target ABI handling.
  - Broadly covers type matrix + tuple arity + narrow/wide (`_q`) variants, so it is a high-surface regression net for changes in `arm_neon.h`, Clang builtin lowering, or LLVM intrinsic naming.

- Risks:
  - Very copy-paste-heavy; omissions or inconsistent checks are easy to miss.
  - The checks are structurally brittle: harmless IR reshaping, alignment changes, or memcpy elimination could fail the test.
  - Shared regexes like `half|i16` improve cross-target reuse but reduce specificity.
  - Coverage is uneven in places; some entries assert less of the final epilogue/return path than others, so a subset of ABI regressions could slip through.

- Study notes:
  - Read this as a matrix test, not as individual business logic; the signal is in recurring lowering templates.
  - The most instructive comparisons are `A64` vs `A32`, `_q` vs non-`_q`, and plain `ld1xN` vs replicated `ldNr`/`vldNdup`.
  - If tracing a failure, first identify the family: tuple load (`vld1*_xN`) or duplicate structure load (`vld{2,3,4}*_dup`), then inspect intrinsic name, tuple struct type, alignment, and return convention.
