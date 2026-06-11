# Research: sources/llvm-project/clang/test/OpenMP/target_exit_data_nowait_messages.cpp

Source group: `group-005923-71cb95f59a26`
Grouped report: `Docs/researches/groups/group-005923-71cb95f59a26_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_exit_data_nowait_messages.cpp`
Purpose: Diagnostics for `nowait` syntax and placement on `target exit data`, with versioned expectations for OpenMP 5.1/5.2 vs 6.0.

Important symbols/configuration: Covers invalid directive word order, bogus `nowait(...)` spellings, interaction with `device`, undeclared identifier handling in `nowait(S1)`, and duplicate `nowait` clauses. The `RUN` lines separate earlier “ignored extra tokens” behavior from OpenMP 6.0’s stricter parsing.

Dependencies/integration role: This is parser-compatibility coverage for evolving clause grammar. It also checks the newer directive spelling in diagnostics: `target_exit_data`.

Risks/study notes: Like the enter-data counterpart, the main fragility is exact diagnostic wording across spec versions. Useful if studying OpenMP 6.0 parser tightening around formerly token-ignored clause forms.
