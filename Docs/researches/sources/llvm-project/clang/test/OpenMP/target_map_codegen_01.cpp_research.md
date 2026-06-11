# Research: sources/llvm-project/clang/test/OpenMP/target_map_codegen_01.cpp

Source group: `group-005925-30f09505bf88`
Grouped report: `Docs/researches/groups/group-005925-30f09505bf88_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_01.cpp`
- **Purpose:** Implicit-map coverage for references: `int &` to scalar and `int *&` to pointer.
- **Important symbols/configuration:** `implicit_maps_reference(int a, int *b)` first targets `++i` where `i` aliases `a`, then `++p` where `p` aliases `b`. The first check expects scalar-by-value style mapping; the second expects pointer-value capture with map type `544`.
- **Dependencies/integration role:** Tests Clang’s distinction between reference-to-scalar capture and reference-to-pointer capture during target lowering.
- **Risks/study notes:** The semantic rule is “map the referenced object/value shape, not the C++ reference wrapper.” This file is useful when debugging whether a reference should decay to scalar copy or pointer payload.
