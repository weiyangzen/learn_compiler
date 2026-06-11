# Research: sources/llvm-project/clang/test/Modules/DebugInfoSubmodules.c

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/DebugInfoSubmodules.c`
Debug-info regression for submodule scopes when importing `DebugSubmoduleA.h`, which brings `B` transitively. Symbols `struct A/B` live in separate `DIModule`s. Risk/study: uses `-debug-only=pchcontainer`, so assert-enabled/internal logging paths matter.
