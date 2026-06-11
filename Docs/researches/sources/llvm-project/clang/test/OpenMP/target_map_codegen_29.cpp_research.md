# Research: sources/llvm-project/clang/test/OpenMP/target_map_codegen_29.cpp

Source group: `group-005927-1be2d702879a`
Grouped report: `Docs/researches/groups/group-005927-1be2d702879a_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_29.cpp`
- Purpose: tests deep-copy mapping for a derived struct containing pointer members both in the derived type and in its base subobject.
- Important symbols/configuration: `Base` with `ptrBase`, `valBase`, `ptrBase1`; derived `StructWithPtr`; `map_with_deep_copy()` uses `#pragma omp target map(s, s.ptr1[0:1], s.ptrBase1[0:1])`; `CK30` prefixes define expected six-entry map tables.
- Dependencies: depends on C++ inheritance layout, base-subobject GEPs, and OpenMP deep-copy style attachment entries for explicit pointee maps combined with aggregate mapping.
- Integration role: ensures Clang emits both the aggregate `s` map entry and separate explicit pointer-member mappings for `s.ptr1` and inherited `s.ptrBase1`, each with matching attach entries.
- Risks: target-ABI layout or inheritance-lowering changes can shift offsets; deep-copy map table order is also easy to perturb.
- Study notes: this file is a compact inheritance-focused counterpart to the larger struct-field suite in `_23.cpp`; pay attention to how derived-member and base-member pointer fields are handled symmetrically.
