# Research: sources/llvm-project/clang/test/OpenMP/target_map_codegen_23.cpp

Source group: `group-005927-1be2d702879a`
Grouped report: `Docs/researches/groups/group-005927-1be2d702879a_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_23.cpp`
- Purpose: regression test for Clang OpenMP target-map codegen on nested struct fields, pointer members, array sections, and multi-level attachment chains. It validates how `map(...)` clauses lower into base-pointer/pointer/size/map-type tables for many explicit member expressions.
- Important symbols/configuration: `SA`, `SB`, `SC`; `explicit_maps_struct_fields(int)`; many `Region XX` blocks; `CK24`/`CK24-32`/`CK24-64` check prefixes; repeated `-fopenmp`, `-fopenmp-version=45/50`, PCH, and SIMD-only runs. `SIZE##`/`MTYPE##` constants encode expected mapping sizes and flags such as `TO`, `FROM`, `ATTACH`, `ALLOC`, `MEMBER_OF`, `IMPLICIT`, `PARAM`.
- Dependencies: depends on Clang `-emit-llvm` output shape, `__tgt_target_kernel` call formation, LLVM `FileCheck`, and target ABI differences between 32-bit i386 and 64-bit powerpc64le for pointer size/layout.
- Integration role: covers a broad slice of the OpenMP lowering path for member-access map expressions like `p->s.s.a`, `p->b[:5]`, `p->s.sp[3]->a`, and `p->p->p->p->a`, ensuring the mapper builds correct GEP chains and attachment entries.
- Risks: very brittle to IR naming/layout changes, target data layout changes, or map-flag encoding changes; the test hard-codes many offsets and sizes, so benign refactors in codegen can require large updates.
- Study notes: compare regions by pattern: direct scalar member map, nested aggregate member map, array-section map with extra size slot, and pointer-chase map with implicit base entry plus attach entry. Regions 17/19/20/21/24 are especially useful for understanding deep pointer attachment lowering.
