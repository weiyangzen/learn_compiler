# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/UniqueDWARFASTType.h

## Purpose
`UniqueDWARFASTType.h` declares lightweight containers used by the DWARF parser to maintain one AST type per unique DWARF type identity. It supports lookup by unique name plus DIE/declaration details and can update an entry from a forward declaration to a definition.

## Important APIs/data structures
`UniqueDWARFASTType` stores a `TypeSP`, source `DWARFDIE`, `Declaration`, byte size, and a boolean indicating whether the DIE is a forward declaration. `UpdateToDefDIE` updates the stored type ID, declaration, byte size, and forward-declaration state when a definition DIE is found.

`UniqueDWARFASTTypeList` owns a vector of entries and exposes `Append`, `GetSize`, and `Find`. `UniqueDWARFASTTypeMap` maps unique-name C strings to lists and exposes `Insert` and `Find`.

## Control flow
DWARF parsing inserts a type entry under its unique name. Later lookups use the unique name to find the candidate list, then delegate to list-level matching against tag, declaration, byte size, forward-declaration state, and parent context. When a full definition replaces a forward declaration, `UpdateToDefDIE` adjusts the associated `Type` user ID.

## Dependencies
The header depends on `DWARFDIE`, LLDB `Declaration`, `Type`, `ConstString`, `TypeSP`, and LLVM `DenseMap`.

## Integration points
The map is held by `SymbolFileDWARF` and `SymbolFileDWARFDebugMap`, and DWO files delegate back to the base map. It integrates with `DWARFASTParserClang::ParseCXXMethod` through the type ID update comment.

## Risks
The map key is `const char *` from `ConstString`; it relies on stable interned string storage. Updating a type ID during forward-to-definition promotion is necessary for later method parsing, so missing that transition can leave methods attached to the wrong DIE identity.

## Test/build signals
Tests should cover repeated unique names, forward declarations followed by definitions, C++ method parsing after type ID update, and lookups with same name but distinct parent contexts or byte sizes.
