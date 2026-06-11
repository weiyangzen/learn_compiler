# Research: sources/llvm-project/clang/test/Parser/extension.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/extension.c`
- Purpose: checks `__extension__` handling at top level and in declaration/expression positions in C89 pedantic mode.
- Key details: top-level typedef suppresses `long long` pedantic noise; within `bar`, `__extension__` prefixes both a declaration and expressions, while the bare assignment form still warns on `long long`.
- Integration/risk/study notes: good reference for where `__extension__` alters diagnostic behavior.
