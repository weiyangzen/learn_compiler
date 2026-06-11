# Research: sources/llvm-project/clang/test/OpenMP/target_map_codegen_06.cpp

Source group: `group-005925-30f09505bf88`
Grouped report: `Docs/researches/groups/group-005925-30f09505bf88_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_06.cpp`
- **Purpose:** Implicit-map behavior for `double` scalars, with architecture-dependent lowering.
- **Important symbols/configuration:** `implicit_maps_double(int a)` creates `double d`. On 64-bit, `d` fits in pointer-sized value transport and uses map type `800`; on 32-bit, checks expect map type `673` and by-reference `to` mapping.
- **Dependencies/integration role:** Validates ABI-sensitive target lowering of scalar types larger than pointer width on 32-bit targets.
- **Risks/study notes:** This is a core portability test. The key lesson is that “implicit scalar” is not always passed by immediate value; representation depends on target pointer size and data width.
