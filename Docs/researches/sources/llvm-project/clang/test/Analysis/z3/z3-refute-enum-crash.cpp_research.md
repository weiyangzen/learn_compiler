# Research: sources/llvm-project/clang/test/Analysis/z3/z3-refute-enum-crash.cpp

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/z3/z3-refute-enum-crash.cpp`
- `Purpose:` Regression for z3 refutation over enums whose symbolic width differs from promoted arithmetic width.
- `Key symbols/config:` Scoped and unscoped enums with `unsigned char` backing are cast/anded into `int` expressions, then dumped under a constrained branch.
- `Dependencies/integration:` Runs with and without `crosscheck-with-z3` and with/without symbolic integer casts.
- `Risks/study notes:` The visible expected dumps show the distinction between explicit symbolic casts and legacy missing-cast behavior.
