# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/NativePDB/PdbSymUid.h

## Purpose
`PdbSymUid.h` declares NativePDB's unique ID scheme for PDB records. It provides typed IDs for different PDB record locations and a compact `PdbSymUid` wrapper that converts them to LLDB opaque user IDs.

## Important APIs/data structures
`PdbSymUidKind` identifies compilands, compiland symbols, public/global symbols, types, and field-list members. Typed structs include `PdbCompilandId`, `PdbCompilandSymId`, `PdbGlobalSymId`, `PdbTypeSymId`, and `PdbFieldListMemberId`.

`PdbSymUid` stores a `uint64_t` representation and exposes constructors from each typed ID, `toOpaqueId`, `kind`, and typed `as*` decoders. `toOpaqueUid` is a template helper. `SymbolAndUid` pairs a `CVSymbol` with its UID.

## Control flow
NativePDB creates typed IDs at parse sites, wraps them in `PdbSymUid` when storing in LLDB-facing objects, and later decodes them to locate records in module streams, global/public streams, TPI/IPI streams, or field lists.

## Dependencies
The header depends on LLVM CodeView symbol records and type indices, LLVM PDB types, LLDB assertions and user-id types.

## Integration points
The IDs are used by `PdbIndex`, `CompileUnitIndex`, `PdbAstBuilder`, `PdbAstBuilderClang`, `PdbUtil`, and `SymbolFileNativePDB` to maintain stable references to PDB data.

## Risks
The scheme relies on fixed-width packing implemented in the `.cpp`; values exceeding field widths would truncate. Consumers must respect `PdbSymUidKind` before decoding. The `PublicSym` kind exists in the enum, while construction currently uses the global-symbol representation with a public flag.

## Test/build signals
Validation should include UID round trips, opaque ID stability in LLDB `UserID` storage, and decoding IDs to retrieve correct compiland, global, type, and field-list records.
