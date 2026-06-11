# Research: sources/llvm-project/clang/test/OpenMP/target_map_member_expr_array_section_codegen.cpp

Source group: `group-005928-4bd7404ffa1b`
Grouped report: `Docs/researches/groups/group-005928-4bd7404ffa1b_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_member_expr_array_section_codegen.cpp`
Purpose: focused test for `target enter data` / `target exit data` mapping of a member-expression array section inside a templated class constructor/destructor.

- Configuration: `-fopenmp-targets=powerpc64le-ibm-linux-gnu`, with normal compile and PCH replay.
- Important symbols: `template <typename T> struct S`, `template <typename T> struct maptest`, global instance `maptest<float> a`, constants `[[SIZE_ENTER]]`, `[[MAP_ENTER]]`, `[[SIZE_EXIT]]`, `[[MAP_EXIT]]`.
- Core behavior: verifies that `map(alloc : s.data[:6])` and `map(delete : s.data[:6])` compute the section byte size from `&data[6] - &data[0]`, use `this` as base, and emit the correct member-of and delete flags.
- IR integration role: checks lowering to `__tgt_target_data_begin_mapper` in the constructor and `__tgt_target_data_end_mapper` in the destructor, rather than kernel launch APIs.
- Dependencies: Clang OpenMP data-mapping codegen, mapper runtime entrypoints, template instantiation of member arrays.
- Risks: member-of flag encoding is exact and easy to disturb; constructor/destructor codegen changes or altered struct layout assumptions would invalidate these checks.
- Study notes: this is a compact example of how aggregate-member sections are represented as a pair of entries: a zero-sized container/base entry and a concrete section entry tagged as a member of the first one.
