# Research: sources/llvm-project/clang/test/CodeGen/AArch64/builtin-shufflevector-fp8.c

Source group: `group-005103-af361b4d6523`
Grouped report: `Docs/researches/groups/group-005103-af361b4d6523_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/builtin-shufflevector-fp8.c`
Purpose: verifies `__builtin_shufflevector` lowering for FP8 NEON-style vectors.
Important symbols/configuration: local typedefs for `int8x8_t`, `int8x16_t`, `mfloat8x8_t`, `mfloat8x16_t` using `neon_vector_type` and `__mfp8`. Static-mask tests are `test_8x8` and `test_8x16`; dynamic-mask tests are `test_8x8_v` and `test_8x16_v`.
Dependencies/integration role: shows that FP8 vectors are represented as `<N x i8>` in IR. Constant-index shuffles become one `shufflevector`; dynamic-index forms become masked per-lane extracts/inserts, with indices AND-masked by `7` or `15`.
Risks/study notes: dynamic cases are intentionally verbose and fragile because they check scalarized IR structure exactly. Useful study point: this file demonstrates frontend lowering of the builtin itself, not target-specific NEON shuffle instructions.
