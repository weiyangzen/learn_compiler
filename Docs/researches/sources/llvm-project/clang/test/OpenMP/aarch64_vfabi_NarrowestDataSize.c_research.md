# Research: sources/llvm-project/clang/test/OpenMP/aarch64_vfabi_NarrowestDataSize.c

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/aarch64_vfabi_NarrowestDataSize.c`
Purpose: verifies AArch64 VFABI name mangling for `#pragma omp declare simd` when `<vlen>` is derived from Narrowest Data Size (NDS). Important symbols are the SIMD-declared functions (`NDS_is_sizeof_char`, `...short`, `...float_with_linear`, `double_complex...`) plus `do_something()` forcing emission under `-femit-all-decls`; `CHECK-DAG` patterns validate generated `_ZGV...` vector entry names. Dependencies are AArch64 target registration, `+neon`, OpenMP/OpenMP-SIMD front-end handling, and ARM VFABI rules. Risk/study note: the test is sensitive to ABI naming details, especially how `linear(...)` changes NDS by using pointee size.
