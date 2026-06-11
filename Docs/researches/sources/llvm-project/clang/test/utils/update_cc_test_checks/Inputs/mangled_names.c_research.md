# Research: sources/llvm-project/clang/test/utils/update_cc_test_checks/Inputs/mangled_names.c

Source group: `group-006097-8a6e216702aa`
Grouped report: `Docs/researches/groups/group-006097-8a6e216702aa_research.md`

## `sources/llvm-project/clang/test/utils/update_cc_test_checks/Inputs/mangled_names.c`
- Purpose: fixture for ordinary and mangled function naming in C with Clang overloadable extension.
- Important symbols/configuration: plain `test(long,int)` and `__attribute__((overloadable)) test(long,int,int)`.
- Dependencies/integration: `%clang_cc1 -emit-llvm` to `FileCheck`.
- Risks/study notes: highlights the difference between source spelling and IR symbol naming even in C mode.
