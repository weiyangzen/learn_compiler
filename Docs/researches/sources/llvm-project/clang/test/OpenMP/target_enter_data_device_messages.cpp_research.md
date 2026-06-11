# Research: sources/llvm-project/clang/test/OpenMP/target_enter_data_device_messages.cpp

Source group: `group-005923-71cb95f59a26`
Grouped report: `Docs/researches/groups/group-005923-71cb95f59a26_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_enter_data_device_messages.cpp`
Purpose: Diagnostic coverage for the `device(...)` clause on `target enter data` under OpenMP 5.2.

Important symbols/configuration: Cases cover missing parentheses, empty expressions, duplicate `device` clauses, non-integral expressions, incomplete type `S1`, and special accepted constants `-1`/`-2` (`omp_initial_device` / `omp_invalid_device`). It also rejects invalid syntax like `device_num:`.

Dependencies/integration role: This is a pure Sema/parser test for clause validation. It confirms `device` expects an integral/unscoped enum expression and only one instance per directive.

Risks/study notes: The accepted negative values are semantically significant and easy to regress. The file is a compact reference for how strictly Clang parses `device` on data-movement directives.
