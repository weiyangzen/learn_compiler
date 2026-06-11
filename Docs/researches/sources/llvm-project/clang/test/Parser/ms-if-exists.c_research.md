# Research: sources/llvm-project/clang/test/Parser/ms-if-exists.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/ms-if-exists.c`
- Purpose: positive parsing test for Microsoft `__if_exists` / `__if_not_exists` in C mode.
- Key details: checks statement blocks, no-scope behavior for declarations inside the construct, top-level forms, initializer-list usage, and nested forms. Dead branches intentionally contain nonsense that must be ignored.
- Integration/risk/study notes: parser must conditionally skip inactive branches without creating extra scope.
