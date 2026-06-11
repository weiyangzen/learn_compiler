# Research: sources/llvm-project/clang/test/Analysis/copypaste/macros.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/copypaste/macros.cpp`
Checks that macro-generated clones are grouped separately from non-macro clones because their complexity accounting differs. It also documents a current FIXME: empty macros in the AST can cause false-positive grouping behavior.
