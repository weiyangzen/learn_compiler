# Research: sources/llvm-project/clang/test/Tooling/fixed-database.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Tooling/fixed-database.cpp`
Purpose: tests fixed compilation database (`compile_flags.txt`) handling, especially relative `-I`, macro definitions, and fallback failure when flags are removed. `klazz F{}` and inclusion of `fixed-header.h` are the probes. Risks/study: fixed-db flags are relative to the flags file directory, not the source directory.
