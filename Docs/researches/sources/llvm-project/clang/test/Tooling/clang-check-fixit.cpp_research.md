# Research: sources/llvm-project/clang/test/Tooling/clang-check-fixit.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Tooling/clang-check-fixit.cpp`
Purpose: verifies `clang-check -fixit` applies a parser-generated fix-it both with direct command-line compilation and via compilation databases, using absolute and relative paths. The missing semicolon on `typedef int T` is the intentional fix target. Integration role is rewrite plumbing and path handling.
