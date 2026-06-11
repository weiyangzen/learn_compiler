# Research: sources/llvm-project/clang/test/OpenMP/target_map_codegen_05.cpp

Source group: `group-005925-30f09505bf88`
Grouped report: `Docs/researches/groups/group-005925-30f09505bf88_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_05.cpp`
- **Purpose:** Implicit-map test for a host global scalar used inside a target region.
- **Important symbols/configuration:** Global `int Gi;` is modified in `implicit_maps_host_global(int a)`. The checks verify Clang loads the host global value and packages it as an implicit target parameter with map type `800`.
- **Dependencies/integration role:** Tests how host globals participate in capture lowering when they are not explicitly mapped.
- **Risks/study notes:** The 64-bit vs 32-bit checks differ in how the source value is materialized, but the kernel still receives a scalar payload. This file is useful for separating “host global capture” from explicit global variable mapping semantics.
