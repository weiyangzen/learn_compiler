# Research: sources/llvm-project/clang/test/OpenMP/target_enter_data_if_messages.cpp

Source group: `group-005923-71cb95f59a26`
Grouped report: `Docs/researches/groups/group-005923-71cb95f59a26_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_enter_data_if_messages.cpp`
Purpose: Diagnostic coverage for `if(...)` on `target enter data`, including plain conditions and directive-name modifiers.

Important symbols/configuration: Tests missing/empty expressions, duplicate `if` clauses, incomplete type operands, malformed assignments, and the only allowed modifier form `if(target enter data: ...)`. It also intentionally triggers an uninitialized-warning case in `xxx`.

Dependencies/integration role: Guards parser and Sema handling of OpenMP clause modifiers and duplicate-clause rules. The `-verify` expectations distinguish allowed modifier names from rejected ones such as `target data` or `for`.

Risks/study notes: This test is very syntax-driven; minor parser wording changes will break it. Useful for learning the directive-name-modifier rule: once a directive-name-specific `if` is present, an additional generic `if` is rejected.
