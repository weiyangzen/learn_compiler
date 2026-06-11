# Research: sources/llvm-project/clang/test/OpenMP/target_map_codegen_15.cpp

Source group: `group-005926-5ec8da72d45b`
Grouped report: `Docs/researches/groups/group-005926-5ec8da72d45b_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_15.cpp`
Purpose: validates implicit mapping for a templated free function where the captured value is a scalar local (`res`) and the template parameter is a non-type constant (`y`).

Important symbols/configuration: `template<int y> int foo(int d)` and `implicit_maps_templated_function`. `CK16` checks a two-entry map table: private captured scalar plus sentinel entry. The kernel signature is checked as a single integer argument plus trailing runtime pointer. `SIMD-ONLY15` again ensures no target runtime under SIMD-only mode.

Dependencies/integration role: same `clang_cc1`/FileCheck/PCH/offload pipeline as neighboring tests, but focused on the simplest templated-function capture case rather than class members.

Risks/study notes: useful baseline for comparing against more complex templates. Main fragility is exact integer-width handling and the specific `800`/`288` map-type encodings.
