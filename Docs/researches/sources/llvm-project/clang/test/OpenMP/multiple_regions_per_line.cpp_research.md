# Research: sources/llvm-project/clang/test/OpenMP/multiple_regions_per_line.cpp

Source group: `group-005882-187eb2fa08b6`
Grouped report: `Docs/researches/groups/group-005882-187eb2fa08b6_research.md`

## `sources/llvm-project/clang/test/OpenMP/multiple_regions_per_line.cpp`
- Purpose: regression/codegen test ensuring multiple target regions originating from the same source line get unique offloading entry names and metadata ordinals.
- Important symbols/config: repeated inclusion of `multiple_regions.inc` under different `VALUE` defines, plus macro `A()` containing two `_Pragma("omp target")` blocks. `FileCheck` asserts suffixed symbols `_1`, `_2` and matching `!omp_offload.info` entries with per-line region indices.
- Dependencies/integration/risk: depends on preprocessor expansion, source-location accounting, and offload symbol mangling. High-value ABI/tooling test because duplicate names or metadata collisions break host-device linking/debugging.
