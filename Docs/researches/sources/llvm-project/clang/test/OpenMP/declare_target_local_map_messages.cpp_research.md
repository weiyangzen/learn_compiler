# Research: sources/llvm-project/clang/test/OpenMP/declare_target_local_map_messages.cpp

Source group: `group-005848-8e1c4e85fa6e`
Grouped report: `Docs/researches/groups/group-005848-8e1c4e85fa6e_research.md`

## `sources/llvm-project/clang/test/OpenMP/declare_target_local_map_messages.cpp`
- Purpose: semantic diagnostics for the OpenMP 6.0 rule that device-local variables must not appear in `map` clauses.
- Important symbols/config: device-local globals `x_local`, `arr_local`, `s_local`; negative coverage across `target`, `target data`, `target enter data`, `target exit data`, and multiple map-types (`tofrom`, `to`, `from`, `alloc`, `delete`).
- Dependencies/integration: pure `-verify` parser/sema test, run once with and once without a registered offload target to ensure diagnostics are frontend-driven.
- Risks/study notes: narrow scope by design; it does not test subobjects/sections of local vars, only whole variables and arrays.
