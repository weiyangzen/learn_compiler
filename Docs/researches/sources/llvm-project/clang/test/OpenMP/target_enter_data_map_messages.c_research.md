# Research: sources/llvm-project/clang/test/OpenMP/target_enter_data_map_messages.c

Source group: `group-005923-71cb95f59a26`
Grouped report: `Docs/researches/groups/group-005923-71cb95f59a26_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_enter_data_map_messages.c`
Purpose: Validates `map(...)` requirements and restrictions for `target enter data` in both C and C++ frontends, with and without OpenMP extensions.

Important symbols/configuration: The file checks that at least one `map` clause is required, that a map type is mandatory, and that only `alloc`/`to`-family forms are permitted here while `tofrom`, `from`, `release`, and `delete` are rejected. It also checks modifier restrictions, especially rejection of `ompx_hold` even when extensions are enabled.

Dependencies/integration role: This is a Sema policy test for directive-specific map-type legality, not a lowering test. Dual-language `RUN` lines ensure consistent behavior in C and C++ parsing.

Risks/study notes: The spec-vs-extension split is encoded directly in diagnostics. Good reference for the directive-specific subset of legal map types and modifiers on `target enter data`.
