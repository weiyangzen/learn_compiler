# Research: sources/llvm-project/llvm/lib/DebugInfo/CodeView/TypeIndex.cpp

Source group: `group-006321-3ba6f559a7ab`
Grouped report: `Docs/researches/groups/group-006321-3ba6f559a7ab_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/TypeIndex.cpp`
- Purpose: maps CodeView simple type indices to readable names and provides printer support for both simple and complex `TypeIndex` values.
- Important symbols: static `SimpleTypeNames` table stores canonical names with a trailing `*`; `TypeIndex::simpleTypeName` strips that `*` for direct types and keeps it for pointer modes, with a special case for `std::nullptr_t`; `printTypeIndex` prints both the numeric index and, when available, a resolved type name via `TypeCollection`.
- Dependencies / integration / risks: simple-type coverage is table-driven and incomplete values fall back to `"<unknown simple type>"`. `printTypeIndex` depends on a functioning `TypeCollection::getTypeName` for complex types.
