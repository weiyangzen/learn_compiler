# Research: sources/llvm-project/clang/test/OpenMP/target_map_codegen_08.cpp

Source group: `group-005925-30f09505bf88`
Grouped report: `Docs/researches/groups/group-005925-30f09505bf88_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_08.cpp`
- **Purpose:** Implicit-map test for fixed-size local arrays.
- **Important symbols/configuration:** `implicit_maps_array(int a)` creates `double darr[2]`. Checks expect size `16` and map type `547` (`tofrom` target parameter plus implicit).
- **Dependencies/integration role:** Verifies that arrays are passed to the kernel as pointers to the aggregate storage, not scalar immediates.
- **Risks/study notes:** The important distinction versus scalars is that implicit array mapping is by storage region with `tofrom` semantics. Useful as a baseline for later VLA and struct-member mapping cases.
