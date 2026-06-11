# Research: sources/llvm-project/clang/test/Driver/darwin-simulator-macro.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-simulator-macro.c`
Purpose: verifies simulator deployment options define `__APPLE_EMBEDDED_SIMULATOR__` regardless of spelling (`mios`, `miphonesimulator`, `mtvos`, `mwatchos`, etc.). Role: preprocessor ABI surface for simulator builds. Risk: alias options must stay normalized.
