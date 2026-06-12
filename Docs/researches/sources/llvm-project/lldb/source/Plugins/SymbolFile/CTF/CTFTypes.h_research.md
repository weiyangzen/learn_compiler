# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/CTF/CTFTypes.h

## Purpose
Defines in-memory model classes for Compact C Type Format records parsed by `SymbolFileCTF`. These lightweight structs represent CTF type kinds before they are converted into LLDB/Clang `Type` and `CompilerType` objects.

## Important APIs/data structures
`CTFType` is the base struct with `Kind`, `uid`, and `name`. Derived structures include `CTFInteger`, `CTFModifier`, `CTFPointer`, `CTFConst`, `CTFVolatile`, `CTFRestrict`, `CTFTypedef`, `CTFArray`, `CTFEnum`, `CTFFunction`, `CTFRecord`, `CTFStruct`, `CTFUnion`, and `CTFForward`. Records and enums own vectors of field/value descriptors; function types own return type, argument type UIDs, and a variadic flag.

## Control flow
The header is data-only. `SymbolFileCTF::ParseType` constructs these objects from raw CTF data, stores them by UID, and later `CreateType` dispatches based on `kind` to produce LLDB types. LLVM-style `classof` helpers allow `isa`/`dyn_cast` checks.

## Dependencies
The file depends on `lldb/lldb-types.h`, `llvm::StringRef`, and standard vector/assert availability through included or transitive headers. It deliberately avoids Clang or LLDB symbol-heavy dependencies.

## Integration points
These structures are the parse-layer contract between raw CTF binary decoding and higher-level type creation in `SymbolFileCTF.cpp`. Their UID references link modifiers, arrays, typedefs, fields, arguments, and return values to other parsed CTF types.

## Risks
The structs store `llvm::StringRef` values, so lifetime must be tied to the underlying CTF string data in `DataExtractor`. Enum values use `uint32_t`, which may not cover all signed or wide enum encodings. `CTFStruct` and `CTFUnion` exist but `ParseType` currently returns a base `CTFRecord` with struct/union kind.

## Test/build signals
Compile-time validation comes from successful construction and `isa` checks in `SymbolFileCTF`. Runtime signals include correct parsed field counts, enum value counts, function argument counts, and stable string names after the backing CTF data remains alive.
