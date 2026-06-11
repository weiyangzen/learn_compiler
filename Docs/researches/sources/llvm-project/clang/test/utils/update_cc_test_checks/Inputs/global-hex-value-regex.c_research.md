# Research: sources/llvm-project/clang/test/utils/update_cc_test_checks/Inputs/global-hex-value-regex.c

Source group: `group-006097-8a6e216702aa`
Grouped report: `Docs/researches/groups/group-006097-8a6e216702aa_research.md`

## `sources/llvm-project/clang/test/utils/update_cc_test_checks/Inputs/global-hex-value-regex.c`
- Purpose: verifies matching/replacement logic for global initializers expressed in hexadecimal and decimal.
- Important symbols/configuration: local statics `hex`/`dec` in two functions with different constant values.
- Dependencies/integration: simple IR-to-FileCheck flow.
- Risks/study notes: this is about regex normalization of literal values in generated checks.
