# Research: sources/llvm-project/clang/test/OpenMP/target_map_codegen_17.cpp

Source group: `group-005926-5ec8da72d45b`
Grouped report: `Docs/researches/groups/group-005926-5ec8da72d45b_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_17.cpp`
Purpose: validates implicit mapping in a function template parameterized by type rather than non-type value.

Important symbols/configuration: `template<typename T> int foo(T d)` and `implicit_maps_template_type_capture`. `CK18` checks that an `int` instantiation still lowers through the generic template path into the same two-entry map table pattern used for scalar captures.

Dependencies/integration role: complements `target_map_codegen_15.cpp` by covering type-template instantiation and ensuring template-dependent arithmetic does not perturb capture packaging.

Risks/study notes: low-complexity but important as a guard against template instantiation regressions. Most brittle points are the exact target-kernel argument shape and pointer-size-dependent loads.
