# Research: sources/llvm-project/clang/test/utils/update_cc_test_checks/Inputs/global-value-regex.c

Source group: `group-006097-8a6e216702aa`
Grouped report: `Docs/researches/groups/group-006097-8a6e216702aa_research.md`

## `sources/llvm-project/clang/test/utils/update_cc_test_checks/Inputs/global-value-regex.c`
- Purpose: similar to the previous file, but for unnamed zero-initialized local statics.
- Important symbols/configuration: duplicate `static int i, j;` in `foo` and `bar`.
- Dependencies/integration: simple fixture for global symbol/value pattern rewriting.
- Risks/study notes: targets name/value regex stability across repeated patterns.
