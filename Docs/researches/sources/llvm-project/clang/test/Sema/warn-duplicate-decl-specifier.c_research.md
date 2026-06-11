# Research: sources/llvm-project/clang/test/Sema/warn-duplicate-decl-specifier.c

Source group: `group-006058-08d13b801705`
Grouped report: `Docs/researches/groups/group-006058-08d13b801705_research.md`

## `sources/llvm-project/clang/test/Sema/warn-duplicate-decl-specifier.c`
- Purpose: validates duplicate declaration-specifier warnings in C and C++ compatibility mode.
- Important symbols: `const const int`, duplicated `address_space(1)` attributes, and mixed duplicate `volatile const`.
- Dependencies/integration: run under both C and C++ and with/without `-Wduplicate-decl-specifier`; also checked via `-Wc++-compat`.
- Risks/study notes: note that Clang treats this as a warning even in C++, preserving GCC-compatibility value without hard erroring.
