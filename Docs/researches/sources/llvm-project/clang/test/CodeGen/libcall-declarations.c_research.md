# Research: sources/llvm-project/clang/test/CodeGen/libcall-declarations.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/libcall-declarations.c`
Purpose: giant declaration-attribute audit for standard math/complex libcalls under normal and `-fmath-errno` modes. The `use[]` table forces emission of declarations for dozens of functions, and FileCheck asserts `nounwind`, `willreturn`, and `memory(...)` properties, plus which functions lose pure/readnone-like attributes when errno semantics apply. Dependencies are C and C++ modes, Darwin/x86_64 targets, complex ABI lowering, and libcall knowledge in Clang. Integration role: ensures frontend-built declarations carry precise optimizer-visible attributes. Risk/study note: this file is about declaration quality, not call lowering; `lgamma` and many complex funcs are intentionally not `memory(none)`.
