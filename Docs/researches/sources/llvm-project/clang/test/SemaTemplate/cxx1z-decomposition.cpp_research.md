# Research: sources/llvm-project/clang/test/SemaTemplate/cxx1z-decomposition.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/cxx1z-decomposition.cpp`
Purpose: tests structured binding decomposition in templates with aggregates, arrays, tuple-like types, and mismatch diagnostics.

- Configuration: `%clang_cc1 -std=c++1z -verify`.
- Important symbols: `decomp`, tuple customization for `C`, and sample types `A/B/C/D/E`.
- Dependencies: structured bindings plus tuple protocol (`std::tuple_size`, `tuple_element`) and aggregate decomposition.
- Integration role: checks template instantiation produces correct diagnostics for wrong element counts and type mismatches after decomposition.
- Risks: one template function drives several different decomposition modes; errors from later return expression (`a + b`) are intentionally type-dependent on decomposed bindings.
- Study notes: `D` triggers element-count failure; `E` reaches the return-type mismatch because one binding is `int*`.
