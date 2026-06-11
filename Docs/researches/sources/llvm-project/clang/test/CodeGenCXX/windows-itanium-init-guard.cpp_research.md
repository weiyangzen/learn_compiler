# Research: sources/llvm-project/clang/test/CodeGenCXX/windows-itanium-init-guard.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/windows-itanium-init-guard.cpp`
Purpose: ensure local-static guard variables inherit the DLL storage class of the guarded variable, preventing cross-module linkage failures when initialization is inlined. Important symbols are `foo::Get`, local static `Singleton`, its guard `_ZGV...`, and `API` macro variations (`none`, `dllexport`, `dllimport`). Dependencies are Windows/PS Itanium DLL storage propagation and local static initialization lowering. Risk/study note: this is linker-facing correctness; mismatched storage on the guard variable is enough to break consumers.
