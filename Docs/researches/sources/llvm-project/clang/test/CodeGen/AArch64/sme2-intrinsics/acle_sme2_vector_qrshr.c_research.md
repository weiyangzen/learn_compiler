# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_vector_qrshr.c

Source group: `group-005119-10c5050d2673`
Grouped report: `Docs/researches/groups/group-005119-10c5050d2673_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_vector_qrshr.c`
Purpose: validates tuple narrowing/rounding/shift-right saturation intrinsics returning narrower single vectors.

Important symbols/config:
- Uses `opt -passes=...` instead of `-p ...`, but still targets the same IR normalization flow.
- Overloaded/non-overloaded `SVE_ACLE_FUNC`.
- Covers several intrinsic families:
  - `svqrshr_n_*`
  - `svqrshrn_n_*`
  - `svqrshru_n_*`
  - `svqrshrun_n_*`
- Expected IR uses `uqrshr`, `sqrshr`, `uqrshrn`, `sqrshrn`, `sqrshru`, `sqrshrun` with `x2`/`x4` tuple sources.
- Shift amounts are compile-time constants such as `8`, `16`, `32`, `64`.

Dependencies/integration role:
- Bridges ACLE narrowing APIs to LLVM tuple-aware narrowing intrinsics and checks the result ABI collapse from tuple input to single output vector.
- Strongly tied to immediate handling and signedness-specific intrinsic choice.

Risks/study notes:
- Constant shift values are central; wrong immediates would still compile but fail the FileCheck patterns.
- The test matrix mixes signed source, unsigned result, and narrowing forms, so signedness confusion is the main maintenance hazard.
