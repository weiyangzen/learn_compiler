# Research: sources/llvm-project/clang/test/utils/update_cc_test_checks/Inputs/def-and-decl.c

Source group: `group-006097-8a6e216702aa`
Grouped report: `Docs/researches/groups/group-006097-8a6e216702aa_research.md`

## `sources/llvm-project/clang/test/utils/update_cc_test_checks/Inputs/def-and-decl.c`
- Purpose: ensures generated `CHECK` lines are inserted near a function definition, not its prior declaration.
- Important symbols/configuration: forward declarations for `foo` and `empty_function`, later definitions, and a call site in `main`.
- Dependencies/integration: single compile-to-IR pipeline.
- Risks/study notes: this fixture targets source-rewrite placement logic inside the updater.
