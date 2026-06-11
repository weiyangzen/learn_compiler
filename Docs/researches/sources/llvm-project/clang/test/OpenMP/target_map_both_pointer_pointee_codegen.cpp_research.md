# Research: sources/llvm-project/clang/test/OpenMP/target_map_both_pointer_pointee_codegen.cpp

Source group: `group-005925-30f09505bf88`
Grouped report: `Docs/researches/groups/group-005925-30f09505bf88_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_both_pointer_pointee_codegen.cpp`
- **Purpose:** Codegen test for combinations where a local pointer variable and its pointee/section are both mapped in `target` or `target data`.
- **Important symbols/configuration:** `f1` through `f7` cover `map(ptr)`, `map(ptr[2])`, `map(ptr, ptr[0:2])`, order permutations, and `target data`. Checks lock down `.offload_sizes*`/`.offload_maptypes*` and attach entry generation.
- **Dependencies/integration role:** Exercises lowering rules for pointer base entries, pointee entries, `ATTACH`, and begin/end mapper calls for `target data`.
- **Risks/study notes:** Ordering matters semantically but these tests show Clang normalizes to equivalent runtime payloads in several cases. The sharp edge is attach semantics: the pointee map uses the loaded pointer value as base, while the pointer variable itself is separately mapped as a target parameter.
