# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_device_messages.cpp

Source group: `group-005944-e537cf4130a1`
Grouped report: `Docs/researches/groups/group-005944-e537cf4130a1_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_device_messages.cpp`
Purpose: diagnostics coverage for the `device(...)` clause on `target teams distribute` under OpenMP 5.2.

Important symbols/configuration:
- Tests syntax failures, duplicate `device` clauses, type checking, named-type misuse (`S1`), and value-range validation.
- Special cases verify that `-2` (`omp_invalid_device`) and `-1` (`omp_initial_device`) are accepted, while other negative signed values are rejected.

Dependencies/integration role:
- Encodes frontend rules for parsing and semantically validating device-selector expressions.
- Confirms the compiler distinguishes integral expressions from pointer/double expressions.

Risks:
- Exact accepted sentinel values are part of the diagnostic contract; changes to OpenMP constant handling would affect this test.
- Unsigned wraparound case `device(-10u)` is intentionally accepted by current rules and could change if stricter constant evaluation is added.

Study notes:
- This is a clean clause-focused file: all loops are trivial, so any failure is attributable to `device(...)` parsing/semantics.
- The most important semantic check is the non-negative-or-sentinel requirement for the final device number.
