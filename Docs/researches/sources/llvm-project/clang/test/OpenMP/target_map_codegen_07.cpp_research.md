# Research: sources/llvm-project/clang/test/OpenMP/target_map_codegen_07.cpp

Source group: `group-005925-30f09505bf88`
Grouped report: `Docs/researches/groups/group-005925-30f09505bf88_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_07.cpp`
- **Purpose:** Implicit-map coverage for `float`, a scalar that always fits the pointer-sized immediate path in the checked targets.
- **Important symbols/configuration:** `implicit_maps_float(int a)` converts `a` to `float f` and mutates it in a target region. The expected map type remains `800`.
- **Dependencies/integration role:** Serves as the small-floating-point counterpart to the integer baseline and contrasts with the 32-bit `double` special case.
- **Risks/study notes:** Good control case when debugging scalar width heuristics. Unlike `double`, there is no by-reference fallback path here.
