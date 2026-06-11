# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-mingw.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-mingw.cpp`
Purpose: MinGW naming smoke test showing ordinary C++ functions still mangle while Windows entrypoint names remain plain. `func` should mangle to `_Z4funcv`, while `main`, `wmain`, `WinMain`, `wWinMain`, and `DllMain` remain undecorated on `x86_64-w64-mingw32`. Integration role: protects frontend special-casing for well-known entrypoints. Risk: target-specific entrypoint exceptions are easy to regress during generic mangler changes.
