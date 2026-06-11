# Research: sources/llvm-project/clang/test/Parser/backtrack-crash.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/backtrack-crash.cpp`
Purpose: crash regression for malformed leading `()(` syntax. The expected result is a simple `expected unqualified-id` diagnostic under pedantic mode. Integration role is tentative parsing/backtracking robustness.
