# Research: sources/llvm-project/clang/test/Analysis/ctu/diag/lang-mismatch.c

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/ctu/diag/lang-mismatch.c`
Cross-language mismatch test: importing a C++ AST into a C TU. `extern "C"` makes the USR match, so the failure specifically covers language-kind mismatch rather than symbol lookup.
