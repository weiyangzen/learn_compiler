# Research: sources/llvm-project/clang/test/OpenMP/target_map_codegen_02.cpp

Source group: `group-005925-30f09505bf88`
Grouped report: `Docs/researches/groups/group-005925-30f09505bf88_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_02.cpp`
- **Purpose:** Minimal implicit-map test for a function parameter scalar used directly inside `target`.
- **Important symbols/configuration:** `implicit_maps_parameter(int a)` increments `a` in the target region. Checks again expect map type `800` and by-value kernel argument passing.
- **Dependencies/integration role:** Serves as a small regression guard for parameter capture independent of locals or references.
- **Risks/study notes:** This is effectively the simplest implicit-scalar mapping case. Any change here likely indicates a broad regression in scalar capture lowering.
