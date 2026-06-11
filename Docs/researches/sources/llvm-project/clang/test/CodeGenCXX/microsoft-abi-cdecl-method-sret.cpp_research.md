# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-cdecl-method-sret.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-cdecl-method-sret.cpp`
Locks down that certain 20-byte aggregates on i386 Windows are returned indirectly and, when also passed by value, use `byval` alongside `sret`, including variadic and `__fastcall` member methods. Important symbols are `S`, `C::{variadic_sret,cdecl_sret,byval_and_sret}`, and `A::f`; this is a targeted ABI test for aggregate size thresholds and calling-convention interplay.
