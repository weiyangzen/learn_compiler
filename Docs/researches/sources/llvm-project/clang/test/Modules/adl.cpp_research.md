# Research: sources/llvm-project/clang/test/Modules/adl.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/adl.cpp`
Purpose: tests argument-dependent lookup across imported modules when one module re-exports a `using N::f;`. Key symbols: module `a.x` defines `N::f`, module `a.y` imports and re-exports via `using`. Role: verifies ADL and ordinary lookup behavior differ correctly between direct and indirect imports. Risk: `ONLY_Y` branch changes expected diagnostics.
