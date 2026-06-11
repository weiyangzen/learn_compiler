# Research: sources/llvm-project/clang/test/OpenMP/target_map_codegen_22.cpp

Source group: `group-005926-5ec8da72d45b`
Grouped report: `Docs/researches/groups/group-005926-5ec8da72d45b_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_22.cpp`
Purpose: verifies explicit map clauses that appear inside a captured C++11 lambda body, so mapped variables come through the lambda capture object rather than ordinary locals.

Important symbols/configuration: `explicit_maps_inside_captured(int a)` defines locals `b`, `c[100]`, `d`, then invokes an immediately-called lambda `[&](void){...}();`. `CK23` checks six target regions mapping captured scalar, array, pointer, array section, and pointer section. FileCheck patterns explicitly load through `%class.anon` capture fields before computing map entries.

Dependencies/integration role: key integration test for interaction between C++ lambda capture lowering and OpenMP target mapping. It verifies that Clang threads captured references/pointers through the generated closure object correctly.

Risks/study notes: high value for debugging capture-related regressions. The main study point is the extra indirection: map base/pointer operands are loaded from lambda capture members before section GEPs are formed.
