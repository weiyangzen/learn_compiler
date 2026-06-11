# Research: sources/llvm-project/clang/include/clang/ExtractAPI/TypedefUnderlyingTypeResolver.h

Source group: `group-004801-f2a51d5cbbeb`
Grouped report: `Docs/researches/groups/group-004801-f2a51d5cbbeb_research.md`

## `sources/llvm-project/clang/include/clang/ExtractAPI/TypedefUnderlyingTypeResolver.h`
Purpose: helper for resolving a typedef’s underlying type into declaration or symbol-reference form for ExtractAPI records.

Important symbols/configuration:
- `getUnderlyingTypeDecl(QualType)`
- `getSymbolReferenceForType(QualType, APISet&)`
- `getUSRForType(QualType)`
- Holds `ASTContext&` for type introspection.

Dependencies:
- Uses Clang AST typing APIs and the ExtractAPI `SymbolReference`/`APISet` model.

Integration role:
- Used by typedef visitation to populate `TypedefRecord::UnderlyingType`.

Risks:
- Type resolution policy is hidden in implementation; complex types, aliases, and dependent forms are likely edge cases.
- Returning both declaration and USR forms implies multiple resolution strategies must stay consistent.

Study notes:
- Narrow utility, but important for preserving semantic links from typedefs to underlying symbols instead of raw text only.
