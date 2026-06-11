# Research: sources/llvm-project/clang/test/OpenMP/target_map_both_pointer_pointee_codegen_global.cpp

Source group: `group-005925-30f09505bf88`
Grouped report: `Docs/researches/groups/group-005925-30f09505bf88_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_both_pointer_pointee_codegen_global.cpp`
- **Purpose:** Same pointer-plus-pointee mapping scenarios as the prior file, but with global `int *ptr` instead of a local variable.
- **Important symbols/configuration:** `f1`–`f7` are structurally identical; the FileCheck expectations differ by using `@ptr` for pointer-variable storage and loads from the global before computing pointee addresses.
- **Dependencies/integration role:** Validates that OpenMP target lowering treats globals correctly when constructing base pointer arrays and attach mappings.
- **Risks/study notes:** Useful for contrasting “map the variable object” versus “map the value loaded from the global.” Regressions here often come from confusing global address-of-`ptr` with the pointee address stored inside `ptr`.
