# Research: sources/llvm-project/clang/test/OpenMP/aarch64_vfabi_WidestDataSize.c

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/aarch64_vfabi_WidestDataSize.c`
Purpose: checks AArch64 SVE fixed-length VFABI name generation against Widest Data Size (WDS) constraints for `simdlen(N)`. Important symbols are the `WDS_is_sizeof_*` functions carrying multiple `declare simd simdlen(...)` pragmas; `CHECK-DAG` asserts only legal `_ZGVsM...` variants are emitted. Dependencies are AArch64 target registration, `+sve`, OpenMP/OpenMP-SIMD, and VFABI WDS rules for acceptable vector widths. Risk/study note: rejection is inferred through absence checks, so the test guards both acceptance and filtering logic.
