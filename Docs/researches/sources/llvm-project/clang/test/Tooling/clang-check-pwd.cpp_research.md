# Research: sources/llvm-project/clang/test/Tooling/clang-check-pwd.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Tooling/clang-check-pwd.cpp`
Purpose: regression for logical `PWD` preservation with symlinks during diagnostics. The compile database is real-path based, but FileCheck expects the error path to use the symlinked `.foobar` path. Risks/study: user-facing path rendering versus canonical filesystem paths.
