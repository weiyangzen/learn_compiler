# Research: sources/llvm-project/clang/test/OpenMP/target_exit_data_device_messages.cpp

Source group: `group-005923-71cb95f59a26`
Grouped report: `Docs/researches/groups/group-005923-71cb95f59a26_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_exit_data_device_messages.cpp`
Purpose: Diagnostic coverage for `device(...)` on `target exit data`.

Important symbols/configuration: It mirrors the enter-data device test: missing parens, bad types, duplicate clauses, incomplete type `S1`, accepted `-1/-2`, and rejection of extra syntax like `ancestor:`. Expressions like `-10u + z` are accepted because they are integral.

Dependencies/integration role: Pure clause-validation test for Sema. It ensures directive-specific duplicate-clause and type-check rules are consistent on exit-data.

Risks/study notes: The interesting edge is that only the value category/type is checked here; semantic runtime validity of arbitrary integral expressions is not the subject. Good minimal file for device-clause rules on exit-data.
