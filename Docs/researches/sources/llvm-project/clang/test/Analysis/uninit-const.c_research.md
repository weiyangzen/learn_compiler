# Research: sources/llvm-project/clang/test/Analysis/uninit-const.c

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/uninit-const.c`
- `Purpose:` Large C suite for uninitialized-data diagnostics when passed to const-qualified APIs.
- `Key symbols/config:` Uses `core.CallAndMessage:ArgPointeeInitializedness=true`; covers const pointers, arrays, static arrays, variadics, pointer propagation through assignments and returns, and heap allocations.
- `Dependencies/integration:` Includes `system-header-simulator.h` and mixes `core`, `unix.Malloc`, and `debug.ExprInspection`.
- `Risks/study notes:` The main study axis is distinguishing “uninitialized pointee” from “uninitialized scalar argument”, especially across alias chains and variadic calls.
