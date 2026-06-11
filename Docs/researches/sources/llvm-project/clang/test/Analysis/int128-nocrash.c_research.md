# Research: sources/llvm-project/clang/test/Analysis/int128-nocrash.c

Source group: `group-005041-5a5a3e3c43a4`
Grouped report: `Docs/researches/groups/group-005041-5a5a3e3c43a4_research.md`

## `sources/llvm-project/clang/test/Analysis/int128-nocrash.c`
Purpose: pure no-crash regression for portability analysis when encountering `__int128_t` and `_BitInt(72)` constants in shifts. Important symbols are globals `a` and `b`, and functions `int128`/`withbitint`. Dependency is `optin.portability.UnixAPI` on `x86_64-pc-linux-gnu`. Study note: no diagnostics are expected; success is simply robust type handling.
