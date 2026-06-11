# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-byval-sret.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-byval-sret.cpp`
Tests Microsoft x86 calling convention interactions for member functions returning and taking non-trivial `A` by value under `thiscall`, `__cdecl`, `__stdcall`, and `__fastcall`. The checks pin exact parameter packing (`inalloca`, hidden return pointers, `sret`, register use for `this`/return buffer) both in definitions and calls from `main`; main risk is convention-specific ABI regression.
