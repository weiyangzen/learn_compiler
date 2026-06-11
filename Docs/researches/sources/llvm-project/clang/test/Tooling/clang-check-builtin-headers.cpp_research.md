# Research: sources/llvm-project/clang/test/Tooling/clang-check-builtin-headers.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Tooling/clang-check-builtin-headers.cpp`
Purpose: checks that tooling can still find Clang builtin headers even if `argv[0]` in the compile database points to a nonexistent compiler path. The `#include <stddef.h>` must succeed before the final forced parse error. Risks/study: toolchain/resource-dir discovery independent of the original compiler binary.
