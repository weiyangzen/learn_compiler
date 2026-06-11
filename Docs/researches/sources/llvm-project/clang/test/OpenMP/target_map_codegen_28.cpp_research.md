# Research: sources/llvm-project/clang/test/OpenMP/target_map_codegen_28.cpp

Source group: `group-005927-1be2d702879a`
Grouped report: `Docs/researches/groups/group-005927-1be2d702879a_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_28.cpp`
- Purpose: covers member pointer references inside nested structs/classes, especially `T*&` fields accessed through `this`, member pointers, and reference members.
- Important symbols/configuration: `SSA` has `double *p` and `double *&pr`; `SSB` has `SSA *p` and `SSA *&pr`; `SSB::foo()` contains three target regions mapping `p->pr[:10]`, `pr->p[:10]`, and `pr->pr[:10]`; `CK29` prefixes.
- Dependencies: depends on C++ reference-member layout, `this` capture lowering, nested load/GEP chains, and OpenMP attach map generation.
- Integration role: exercises complex member access paths that mix owning pointers and reference-to-pointer members inside a method context where `this` is implicitly mapped.
- Risks: extremely layout-sensitive and easy to break with codegen cleanup because checks encode precise dereference sequences through `this`, `p`, and `pr`.
- Study notes: each region shares the same high-level map-table pattern: implicit `this`, a pointee array section, and an attach entry. The main difference is which chain of loads leads to the final `double*`.
