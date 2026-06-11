# Research: sources/llvm-project/clang/test/utils/update_cc_test_checks/Inputs/check-globals.c

Source group: `group-006097-8a6e216702aa`
Grouped report: `Docs/researches/groups/group-006097-8a6e216702aa_research.md`

## `sources/llvm-project/clang/test/utils/update_cc_test_checks/Inputs/check-globals.c`
- Purpose: verifies `--check-globals` does not crash even when a RUN line is not a `FileCheck` pipeline.
- Important symbols/configuration: leading `RUN: true`, then a normal IR check; two functions each with local statics.
- Dependencies/integration: targets updater control flow around mixed RUN lines.
- Risks/study notes: this is a harness robustness test, not a language/IR coverage test.
