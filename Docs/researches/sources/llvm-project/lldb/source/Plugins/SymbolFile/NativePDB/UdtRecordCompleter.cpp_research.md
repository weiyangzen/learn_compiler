# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/NativePDB/UdtRecordCompleter.cpp

## Purpose

This file completes Clang record and enum declarations for native PDB UDTs by visiting CodeView member records. It adds bases, fields, static data members, nested typedefs, methods, enumerators, anonymous aggregate reconstruction, and record layout information needed by LLDB expression evaluation.

## Important APIs/data structures

- `UdtRecordCompleter` derives from CodeView type visitor callbacks and implements `visitKnownMember` overloads for base classes, virtual bases, static members, nested types, data members, methods, overloaded methods, enumerators, and ignored records.
- `AddBaseClassForTypeIndex` resolves a CodeView type index to a Clang type and creates a `CXXBaseSpecifier`.
- `AddMethod` resolves method signatures, completes them, deduplicates by method name and `CompilerType`, and adds methods to the Clang C++ record.
- `complete` sorts virtual bases, transfers bases, applies method overrides, finishes fields, builds indirect fields, completes the tag declaration, and installs layout info in `ClangASTImporter`.
- `AddMember` recursively emits fields or synthesized anonymous struct/union records and records field bit offsets in `LayoutInfo`.
- `Record::CollectMember` and `Record::ConstructRecord` collect raw fields by bit offset and reconstruct anonymous unions/structs where MSVC PDB lacks explicit aggregate entities.

## Control flow

Construction captures the PDB type ID, target `CompilerType`, target Clang tag declaration, AST builder, index, declaration-status map, and method deduplication map. It initializes top-level layout bit size and top-level member kind from the CodeView tag kind.

CodeView member visitation accumulates semantic pieces: bases go to `m_bases` and base layout offsets, data fields go into `m_record`, static members are immediately added to the Clang record, nested typedefs are created unless they represent a true nested type, methods are added or deduplicated, and enum values are appended.

When `complete` is called, all accumulated state is committed to Clang. Base classes are sorted and completed before transfer. Fields are structured by `ConstructRecord`, then emitted by `AddMember`. Finally the Clang tag is completed and `ClangASTImporter::LayoutInfo` is installed so LLDB knows actual PDB layout offsets.

## Dependencies

- Native PDB helpers: `PdbAstBuilderClang`, `PdbIndex`, `PdbSymUid`, `PdbUtil`, and `SymbolFileNativePDB`.
- LLDB Clang integration: `TypeSystemClang`, `ClangASTImporter`, `ClangASTMetadata`, `ClangUtil`.
- LLVM CodeView/PDB types: member records, type indices, `TypeDeserializer`, `SymbolDeserializer`, TPI/global streams, and constant symbols.
- LLDB diagnostics/logging and type abstractions: `Type`, `CompilerType`, `LLDBLog`, `Declaration`, and access enumerations.

## Integration points

- Called by the native PDB AST builder when a forward UDT needs completion.
- Uses `SymbolFileNativePDB::GetParentType` to distinguish nested type declarations from nested typedef aliases.
- Updates Clang declaration status and layout through `ClangASTImporter`, enabling later import/type-completion operations.
- Looks up `S_CONSTANT` globals by qualified static-member name to reconstruct constexpr/in-class static constant initializers.
- Uses `SymbolFileNativePDB::anonymous_id` to assign synthetic UIDs to anonymous aggregates created only for preserving layout.

## Risks

- Anonymous union/struct reconstruction is heuristic and layout-preserving rather than source-faithful; malformed or incomplete field offsets can cause fields to be skipped.
- Static constant initializer handling only supports integral/enumeration and selected floating cases with matching widths.
- Method deduplication keys on name and compiler type; subtle qualifiers or overloaded PDB representations may still duplicate or collapse declarations incorrectly.
- Virtual base handling intentionally ignores indirect virtual bases; incorrect CodeView record classification could miss required bases.
- The code assumes many deserializations and Clang declarations succeed, with some `assert`/`lldbassert` paths that would be fragile under corrupted debug info.

## Test/build signals

- Build signals include successful compilation against CodeView member-record visitor macros and Clang AST APIs.
- Important tests include native PDB records with inheritance, virtual inheritance, static constexpr members, overloaded methods, bitfields, anonymous unions/structs, nested typedefs, nested classes, and enums.
- Layout validation should compare LLDB field offsets/base offsets against MSVC-generated layouts, especially for overlapping fields and nested anonymous aggregates.
