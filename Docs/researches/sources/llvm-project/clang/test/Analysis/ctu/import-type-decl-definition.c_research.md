# Research: sources/llvm-project/clang/test/Analysis/ctu/import-type-decl-definition.c

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/ctu/import-type-decl-definition.c`
Split-file regression ensuring CTU can import a function whose parameter uses a forward-declared struct type completed only in the external TU. The CHECK line looks for “CTU loaded AST file”, so the main point is successful type-definition import, not diagnostics.
