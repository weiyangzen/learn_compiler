# Research: sources/llvm-project/clang/test/utils/update_cc_test_checks/Inputs/resolve-tmp-conflict.cpp

Source group: `group-006097-8a6e216702aa`
Grouped report: `Docs/researches/groups/group-006097-8a6e216702aa_research.md`

## `sources/llvm-project/clang/test/utils/update_cc_test_checks/Inputs/resolve-tmp-conflict.cpp`
- Purpose: regression input for temporary-name conflicts in generated checks or rewrites.
- Important symbols/configuration: `foo(int)` uses references named `tmp0` and `tmp1`.
- Dependencies/integration: compiled as C++11 IR.
- Risks/study notes: likely guards the updater against colliding with existing source variable names when inventing placeholders.
