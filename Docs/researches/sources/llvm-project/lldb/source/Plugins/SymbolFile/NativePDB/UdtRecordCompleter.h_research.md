# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/NativePDB/UdtRecordCompleter.h

## Purpose

This header declares `lldb_private::npdb::UdtRecordCompleter`, the CodeView member-record visitor that completes native PDB user-defined types in Clang. It defines the state required to build Clang bases, fields, nested declarations, methods, enum values, and layout metadata.

## Important APIs/data structures

- `UdtRecordCompleter` inherits `llvm::codeview::TypeVisitorCallbacks` and declares a generated `visitKnownMember` override for every CodeView member record kind via `CodeViewTypes.def`.
- Constructor parameters bind the PDB type ID, target `CompilerType`, target Clang `TagDecl`, AST builder, PDB index, declaration-status map, and per-record method set.
- `complete()` finalizes all accumulated record information.
- `IndexedBase` stores virtual-base order data and a `CXXBaseSpecifier`.
- `Member` models either a concrete field or a synthesized anonymous struct/union, including name, bit offset, bit size, Clang `QualType`, access, bitfield width, base offset, and nested fields.
- `Record` contains the top-level `Member`, start offset, and a map of raw field offsets to members; `CollectMember` and `ConstructRecord` support anonymous aggregate reconstruction.
- Private helpers include `AddBaseClassForTypeIndex`, `AddMethod`, `FinishRecord`, and recursive `AddMember`.

## Control flow

The visitor accumulates state while CodeView field-list records are visited. Raw data members are not emitted immediately; they are collected into `Record` so anonymous aggregate shape can be inferred later. Bases, methods, static members, nested typedefs, and enumerators can be applied during visitation. The `complete` method commits all accumulated information to Clang and finalizes layout.

## Dependencies

- `PdbAstBuilderClang`, `PdbIndex`, `PdbSymUid`, and `PdbUtil` provide native PDB type resolution and utility conversions.
- `ClangASTImporter::LayoutInfo` carries base/field offsets into Clang import/layout machinery.
- LLVM CodeView type records and visitor callback definitions provide the member-record dispatch mechanism.
- Clang forward declarations cover base specifiers, qualified types, and tag declarations without pulling all Clang headers into this header.

## Integration points

- Used by the native PDB AST builder during `CompleteType` for class, struct, union, and enum records.
- Receives mutable maps from the AST builder so completed declarations and deduplicated methods stay consistent with the wider native PDB AST state.
- Needs `SymbolFileNativePDB` friendship because implementation accesses native symbol-file internals for parent-type checks and anonymous IDs.

## Risks

- The header's generated visitor method surface changes with CodeView member-record definitions, so upstream CodeView record additions can require implementation updates.
- `Member` combines field and aggregate concepts in one structure; incorrect `kind` transitions can affect recursive layout emission.
- `Record::ConstructRecord` depends on sorted offset grouping and bit-size correctness, making it sensitive to PDB producer differences.
- The method deduplication map keys on opaque compiler types and string refs, so lifetime and canonicalization must remain valid.

## Test/build signals

- Compile-time coverage should catch missing `visitKnownMember` signatures when LLVM CodeView definitions change.
- Runtime tests should complete UDTs with fields, bases, static members, nested aliases, methods, overloaded methods, enum values, anonymous records, and bitfields.
- Layout tests should confirm that `ClangASTImporter::LayoutInfo` receives expected bit sizes, base offsets, and field offsets.
