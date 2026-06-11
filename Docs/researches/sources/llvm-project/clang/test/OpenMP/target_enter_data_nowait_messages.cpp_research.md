# Research: sources/llvm-project/clang/test/OpenMP/target_enter_data_nowait_messages.cpp

Source group: `group-005923-71cb95f59a26`
Grouped report: `Docs/researches/groups/group-005923-71cb95f59a26_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_enter_data_nowait_messages.cpp`
Purpose: Diagnostics for `nowait` placement and syntax on `target enter data`, with behavior split between OpenMP 5.2-and-earlier and 6.0.

Important symbols/configuration: Cases include illegal directive word order, bogus `nowait(...)` forms, duplicate `nowait`, and interaction with other clauses like `device`. The verify prefixes distinguish earlier behavior as “extra tokens ignored” versus OpenMP 6.0 parsing `nowait(...)` as an error.

Dependencies/integration role: Protects parser evolution and clause grammar changes across spec versions. It also checks the newer diagnostic spelling that canonicalizes the directive name as `target_enter_data`.

Risks/study notes: Versioned diagnostics make this file easy to break during parser refactors. Study it for how clause-tokenization changed in OpenMP 6.0.
