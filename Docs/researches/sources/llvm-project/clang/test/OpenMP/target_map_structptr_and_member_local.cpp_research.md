# Research: sources/llvm-project/clang/test/OpenMP/target_map_structptr_and_member_local.cpp

Source group: `group-005929-82f23b7ed465`
Grouped report: `Docs/researches/groups/group-005929-82f23b7ed465_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_structptr_and_member_local.cpp`
Purpose: local-variable analogue of the global struct-pointer/member mapping test.

- Important symbols: local `S s, *ps;` inside `f1`..`f5`.
- Coverage mirrors the global file: pointer-only mapping, member-only mapping with attach, combined pointer/member mapping in both orders, and coalesced mapping of `ps->x` plus `ps->y`.
- IR checks confirm local capture behavior: base pointers originate from local storage/loads rather than globals, but descriptor tables and semantic map-type patterns remain the same.
- `f5` again verifies the computed allocation span from `x` through `y`, plus separate member entries and attach entry.
- Dependencies: OpenMP local capture lowering, member GEP generation, offload descriptor emission, PCH serialization.
- Integration role: ensures the struct-member mapping algorithm is consistent across storage classes and not accidentally special-cased for globals.
- Risks/study notes: paired with the global test, this file is good for isolating whether a regression is in expression canonicalization or in variable-capture codegen.
