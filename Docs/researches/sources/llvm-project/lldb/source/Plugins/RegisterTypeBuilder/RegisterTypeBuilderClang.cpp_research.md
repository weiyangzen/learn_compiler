# Research: sources/llvm-project/lldb/source/Plugins/RegisterTypeBuilder/RegisterTypeBuilderClang.cpp

## Purpose
Implements the Clang register type builder plugin and constructs packed record/enum types from `RegisterFlags`.

## Important APIs and Data Structures
Key functions are `Initialize`, `Terminate`, `CreateInstance`, constructor, and `GetRegisterType`. It uses `ScratchTypeSystemClang`, `CompilerType`, `clang::CXXRecordDecl`, `clang::EnumDecl`, `RegisterFlags::Field`, and `FieldEnum` enumerators.

## Control Flow
`GetRegisterType` obtains the target scratch Clang type system, looks for a cached record named `__lldb_register_fields_<name>`, and creates one if missing. It builds an unsigned field storage type matching the register size, creates per-register-size enum types when fields have enumerators, adds fields in pre-padded order, completes the record, marks it packed, and asserts the byte size matches `RegisterFlags` size.

## Dependencies
Depends on Clang AST declarations, `TypeSystemClang`, `PluginManager`, `RegisterFlags`, and LLDB encoding/language enums.

## Integration Points
Connects architecture register flag metadata to user-visible structured register display and expression/value formatting through Clang compiler types.

## Risks
The code assumes `RegisterFlags` has already padded and sorted fields correctly. Type names are derived from register names and enum IDs, so collisions or invalid identifiers are possible if upstream metadata is bad. The size assertion is debug-only and may not protect release builds.

## Test/Build Signals
Tests should verify field layout, packed size, enum reuse across fields, enum separation by byte size, type caching, and behavior with empty or padded fields.
