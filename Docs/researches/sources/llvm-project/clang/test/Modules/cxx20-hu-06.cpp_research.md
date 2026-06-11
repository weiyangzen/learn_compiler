# Research: sources/llvm-project/clang/test/Modules/cxx20-hu-06.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/cxx20-hu-06.cpp`
Purpose: verifies `-E -fdirectives-only` output can still produce a correct header unit with preserved macros, including builtin `__cplusplus`. Role: directives-only preprocessing compatibility regression. Risk: relies on macro preservation from builtin context too.
