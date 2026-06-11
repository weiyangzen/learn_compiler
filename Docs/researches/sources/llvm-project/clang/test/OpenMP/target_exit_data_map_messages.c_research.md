# Research: sources/llvm-project/clang/test/OpenMP/target_exit_data_map_messages.c

Source group: `group-005923-71cb95f59a26`
Grouped report: `Docs/researches/groups/group-005923-71cb95f59a26_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_exit_data_map_messages.c`
Purpose: Validates legal `map(...)` forms on `target exit data` in C and C++, with extension and non-extension modes.

Important symbols/configuration: Checks that at least one map clause is required, that `map(r)` without type is rejected, and that only `from`, `release`, and `delete` are accepted here while `tofrom`, `alloc`, and `to` are rejected. It also rejects `ompx_hold` as an invalid modifier for this directive.

Dependencies/integration role: Sema policy test for directive-specific map-type restrictions. Dual-language and extension-mode runs ensure consistent parsing and diagnostic wording.

Risks/study notes: This complements the enter-data map test by defining the exit-data legal set. The contrast between accepted `delete/release` and rejected `alloc/to` is the core study point.
