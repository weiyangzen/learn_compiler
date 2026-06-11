# Research: sources/llvm-project/clang/test/OpenMP/target_map_codegen_34.cpp

Source group: `group-005927-1be2d702879a`
Grouped report: `Docs/researches/groups/group-005927-1be2d702879a_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_34.cpp`
- Purpose: validates default mapper expansion on a class member during `map(to: s)` and `map(from: s)` for a class `S` containing a `C` with a declared mapper.
- Important symbols/configuration: `class C { int a; double *b; };`, `#pragma omp declare mapper(C s) map(s.a, s.b[0:2])`; `class S` with fields `a`, `c`, `b`; `default_mapper()` emits one `to` and one `from` target region; `CK34` prefixes check size tables and mapper-function table entries.
- Dependencies: depends on declared-mapper support, class layout, mapping-function pointer arrays, and target map decomposition around a subobject with a custom mapper.
- Integration role: confirms that mapping `s` triggers decomposition into explicit ranges around `s.c`, plus an implicit mapper invocation for `c` via the mapper-function slot.
- Risks: highly coupled to object layout and mapper expansion order; private members in `S` mean field offsets matter even though semantics are unchanged.
- Study notes: focus on the four logical entries: whole-object target param, prefix before `c`, suffix after `c`, and `c` itself with a mapper function pointer. The `to` and `from` cases mirror each other with different flags.
