# Research: sources/llvm-project/clang/test/Analysis/ctor-trivial-copy.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/ctor-trivial-copy.cpp`
Tests trivial-copy handling and lifetime modeling for aggregates and empty structs. Key helpers are `clang_analyzer_dump_lref`, `clang_analyzer_dump_val`, `conjure`, and `clang_analyzer_printState`; the file verifies that trivial copies preserve the same lazy compound value and that store state is materialized only when fields exist. Final regression `gh153782` checks that assumptions on a field survive through returned trivial copies.
