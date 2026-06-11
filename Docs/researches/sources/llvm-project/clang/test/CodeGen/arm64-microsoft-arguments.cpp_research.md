# Research: sources/llvm-project/clang/test/CodeGen/arm64-microsoft-arguments.cpp

Source group: `group-005750-b4535251e69e`
Grouped report: `Docs/researches/groups/group-005750-b4535251e69e_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm64-microsoft-arguments.cpp`
Purpose: regression suite for the Windows AArch64 C++ ABI classifier. Important symbols are the class/struct families `S1`-`S12`, plus `P1/Q1/P2`; the checks distinguish direct vs indirect passing, direct vs indirect return, and `sret`/`inreg` use based on size, base classes, virtual functions, destructors, constructors, copy assignment, and template constructors. Dependencies are C++ special-member semantics and MS mangling/calling convention behavior. Integration role: this is a contract for how Clang maps C++ object properties to the Microsoft ARM64 ABI. Risk/study note: tiny source changes that affect triviality or aggregate-ness can silently flip ABI lowering.
