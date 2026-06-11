# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-array.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-array.cpp`
Purpose: exercises `-Wunsafe-buffer-usage` on C arrays and constant-size/static-sized array heuristics with hardening suggestions enabled. Key cases are local/global/member arrays, constant indices, modulo/bitmask “circular” indexing, string literal subscripts, multidimensional arrays, constexpr-derived indices, and notes suggesting `std::array` conversion for raw arrays. Integration role is defining when plain arrays are flagged as unsafe buffers and when accesses are additionally flagged as unsafe. Study note: many “safe” modulo/bitmask cases are pattern matched, not generally proven.
