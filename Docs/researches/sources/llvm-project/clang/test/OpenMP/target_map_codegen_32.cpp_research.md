# Research: sources/llvm-project/clang/test/OpenMP/target_map_codegen_32.cpp

Source group: `group-005927-1be2d702879a`
Grouped report: `Docs/researches/groups/group-005927-1be2d702879a_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_32.cpp`
- Purpose: similar to `_31.cpp`, but scoped to a member function and `this`, testing `present` on individual members of the current object.
- Important symbols/configuration: `struct ST { int i; int j; void test_present_members(); }`; region uses `map(tofrom: i) map(present, tofrom: j)`; `CK31B` prefixes and `USE`/`NOUSE` variants.
- Dependencies: depends on implicit `this` handling, struct-member mapping relative to `this`, and map-flag propagation for `present`.
- Integration role: verifies that when mapping members of an object inside a method, the synthetic aggregate entry for `this` picks up `present` appropriately even though only one field is explicitly marked.
- Risks: sensitive to `this` capture treatment and dead-use elimination. The test expects different outlined-call signatures depending on whether code under `#ifdef USE` touches the mapped members.
- Study notes: the map table is smaller than `_31.cpp`, so this is the cleaner file for learning how `present` affects a method-local member map.
