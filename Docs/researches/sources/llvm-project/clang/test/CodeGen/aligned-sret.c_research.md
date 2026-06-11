# Research: sources/llvm-project/clang/test/CodeGen/aligned-sret.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/aligned-sret.c`
Purpose: ensures sret parameters carry explicit alignment when returning an aligned aggregate type. Important symbols/config: `simd_double4`, `simd_double4x4`, `matrix_double4x4`, and `ident` expecting `sret(... ) align 16`; integration is ABI lowering for aligned aggregate returns. Risks/study notes: missing sret alignment can miscompile vector/matrix returns on targets relying on stack/result-slot alignment.
