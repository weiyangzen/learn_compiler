# Research: sources/llvm-project/clang/test/OpenMP/target_map_codegen_35.cpp

Source group: `group-005927-1be2d702879a`
Grouped report: `Docs/researches/groups/group-005927-1be2d702879a_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_35.cpp`
- Purpose: tests mapping of a reference data member both as part of the containing object and as an explicit map item.
- Important symbols/configuration: `class S { int a; double &b; }`; `ref_map()` has `#pragma omp target map(to: s, s.b)` and `#pragma omp target map(from: s.b)`; `CK35` prefixes check `PTR_AND_OBJ` map flags and size tables.
- Dependencies: depends on reference-member representation as an underlying pointer, class layout, and OpenMP handling of reference objects versus plain object fields.
- Integration role: ensures the containing-object map covers object storage boundaries correctly, while explicit `s.b` maps use reference-dereference semantics and the `PTR_AND_OBJ` flag instead of ordinary attach handling.
- Risks: reference lowering is ABI-sensitive and easy to regress; these checks assume the reference member is materialized as a stored pointer loaded before mapping.
- Study notes: compare the two pragmas. `map(to: s, s.b)` includes both whole-object coverage and explicit referenced object mapping; `map(from: s.b)` isolates the reference-member case and is the simpler baseline for understanding `PTR_AND_OBJ`.
