# Research: sources/llvm-project/clang/test/Tooling/clang-check-chdir.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Tooling/clang-check-chdir.cpp`
Purpose: ensures paths in a compilation database are resolved relative to the database’s declared `directory`. The include of `"clang-check-test.h"` must succeed only if `clang-check` changes to that directory semantics before compilation. Integration role is compile-command working-directory fidelity.
