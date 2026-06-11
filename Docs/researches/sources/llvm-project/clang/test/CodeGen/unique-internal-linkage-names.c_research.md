# Research: sources/llvm-project/clang/test/CodeGen/unique-internal-linkage-names.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/unique-internal-linkage-names.c`
Purpose: ensures `-funique-internal-linkage-names` does not break overloaded extern/static declarations in C. Symbols `overloaded_external`, `overloaded_internal`, and `markUsed` verify a unique internal name plus sample-profile-related attrs; risk is name uniquing interacting badly with redeclarations.
