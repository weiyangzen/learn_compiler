# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qdmullb.c

Source group: `group-005151-6dbf77f51f7f`
Grouped report: `Docs/researches/groups/group-005151-6dbf77f51f7f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qdmullb.c`
- Purpose: tests signed saturating doubling multiply-long “bottom” builtin `svqdmullb`.
- Important symbols/configuration: verifies widening results `s16/s32/s64`, scalar `_n_*` forms, and lane forms for the widened multiply-long family.
- Dependencies/integration: checks lowering to `llvm.aarch64.sve.sqdmullb.*` and `.lane.*`; source vectors are narrower than destination vectors, making widening visible in the intrinsic signatures.
- Risks/study notes: good file for studying SVE2 widening multiply naming conventions; it only covers valid lane constants and success paths.
