# Research: sources/llvm-project/clang/test/utils/update_cc_test_checks/Inputs/on_the_fly_arg_change.c

Source group: `group-006097-8a6e216702aa`
Grouped report: `Docs/researches/groups/group-006097-8a6e216702aa_research.md`

## `sources/llvm-project/clang/test/utils/update_cc_test_checks/Inputs/on_the_fly_arg_change.c`
- Purpose: verifies in-source `UTC_ARGS` directives can disable and re-enable check generation mid-file.
- Important symbols/configuration: `checks_please`, `no_checks_please`, `checks_again`, plus a manual `CHECK:` line that must be preserved.
- Dependencies/integration: updater parses source comments as control directives.
- Risks/study notes: this is a direct test of updater state transitions and non-destructive rewrite behavior.
