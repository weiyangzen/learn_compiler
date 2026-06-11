# Research: sources/llvm-project/clang/test/OpenMP/target_map_codegen_11.cpp

Source group: `group-005925-30f09505bf88`
Grouped report: `Docs/researches/groups/group-005925-30f09505bf88_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_11.cpp`
- **Purpose:** Implicit-map handling for `float _Complex`, including 32-bit size-related lowering differences.
- **Important symbols/configuration:** `implicit_maps_float_complex(int a)` mirrors the `double` scalar-width test. On 64-bit, the complex value is passed as an immediate-sized payload with map type `800`; on 32-bit, it falls back to by-reference `to` mapping with type `673`.
- **Dependencies/integration role:** Combines scalar-width ABI logic with complex-number storage layout checks.
- **Risks/study notes:** This file shows that the deciding factor is total object width, not “complex” as a special category. The kernel-side checks explicitly index into `{ float, float }` storage.
