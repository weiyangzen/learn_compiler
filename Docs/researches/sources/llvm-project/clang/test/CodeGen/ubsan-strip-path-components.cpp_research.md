# Research: sources/llvm-project/clang/test/CodeGen/ubsan-strip-path-components.cpp

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/ubsan-strip-path-components.cpp`
Purpose: checks filename rewriting inside UBSan source-location metadata via `-fsanitize-undefined-strip-path-components`. `f` passes `__FILE__` and triggers unreachable; the risk is off-by-one stripping across absolute, relative, and platform-specific paths.
