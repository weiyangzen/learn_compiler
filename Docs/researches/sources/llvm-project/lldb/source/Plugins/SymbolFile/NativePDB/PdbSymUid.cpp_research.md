# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/NativePDB/PdbSymUid.cpp

## Purpose
`PdbSymUid.cpp` implements packing and unpacking of NativePDB symbol identities into opaque 64-bit LLDB user IDs. These IDs allow LLDB to refer back to PDB compilands, symbols, globals, types, and field-list members.

## Important APIs/data structures
The file defines internal bitfield representations for generic IDs, compiland IDs, compiland symbol IDs, global symbol IDs, type symbol IDs, and field-list member IDs. Constructors for `PdbSymUid` fill the appropriate representation and store it as `uint64_t`. Accessors `kind`, `asCompiland`, `asCompilandSym`, `asGlobalSym`, `asTypeSym`, and `asFieldListMember` unpack the representation.

`repr_cast` copies bitfield structs to/from integral storage with `memcpy`, and static assertions require each representation to be 8 bytes.

## Control flow
Creating a UID zeroes the representation, assigns tag and fields, and stores the raw bits. Decoding first checks the tag with assertions in typed accessors, then copies the bit representation back into a typed struct and returns the corresponding NativePDB ID.

## Dependencies
The implementation depends on `PdbSymUid.h`, LLVM CodeView type indices, C memory functions, and assertions.

## Integration points
Opaque UIDs are used throughout NativePDB AST building, symbol contexts, variable IDs, type IDs, and compile-unit references. They bridge LLDB's `user_id_t` model with PDB-specific record locations.

## Risks
Bitfield layout is implementation-sensitive even though size is asserted. The comment in the header mentions an 8-bit tag and 48-bit data scheme, while the implementation uses a 4-bit tag and custom field widths. Offsets and type indices must fit within their allocated widths.

## Test/build signals
Tests should round-trip every UID kind, verify tag discrimination, large offset/type-index boundaries, and use decoded IDs to read the original PDB records.
