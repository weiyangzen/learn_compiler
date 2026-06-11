# Research: sources/llvm-project/clang/test/OpenMP/target_map_codegen_10.cpp

Source group: `group-005925-30f09505bf88`
Grouped report: `Docs/researches/groups/group-005925-30f09505bf88_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_10.cpp`
- **Purpose:** Defaultmap-driven scalar mapping test for `double _Complex` under OpenMP 4.5 vs 5.x behavior.
- **Important symbols/configuration:** `implicit_maps_double_complex(int a, int *b)` uses `#pragma omp target defaultmap(tofrom : scalar)`. FileCheck has separate prefixes `CK11_4` and `CK11_5`; OpenMP 4.5 expects both the complex scalar and `b` to be mapped `tofrom`, while 5.x changes the pointer treatment to `544`.
- **Dependencies/integration role:** Encodes version-specific lowering differences for complex scalars and pointer parameters when `defaultmap` is active.
- **Risks/study notes:** This is one of the most policy-heavy tests in the set. The main study point is how OpenMP version changes default scalar/pointer mapping rules without changing user code.
