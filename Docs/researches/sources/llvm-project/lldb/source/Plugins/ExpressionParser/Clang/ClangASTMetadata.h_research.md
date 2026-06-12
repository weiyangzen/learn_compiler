# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangASTMetadata.h

## Purpose
`ClangASTMetadata.h` declares compact metadata stored alongside Clang AST declarations in LLDB. It records identity, Objective-C/C++ object-pointer information, dynamic type hints, and forceful-completion state.

## Important APIs and Data Structures
The class exposes `SetUserID()`, `GetUserID()`, `SetISAPtr()`, `GetISAPtr()`, `SetObjectPtrName()`, `GetObjectPtrLanguage()`, `GetObjectPtrName()`, `HasObjectPtr()`, `GetIsDynamicCXXType()`, `SetIsDynamicCXXType()`, `IsForcefullyCompleted()`, `SetIsForcefullyCompleted()`, and `Dump()`. Storage is a union of user ID/ISA pointer plus bitfields for active union arm and metadata flags.

## Control flow
Setters mark which metadata is valid. `SetObjectPtrName()` only accepts `self` and `this`, mapping them to Objective-C and C++ respectively. Dynamic-CXX state is tri-state through `std::optional<bool>`. Forceful completion is a sticky flag indicating an AST invariant was satisfied without a true definition.

## Dependencies
The header depends on LLDB DWARF/core constants, language enumerations, private enums, and standard optional/string comparison support through included headers.

## Integration points
Type-system and debug-info code attach this metadata to Clang AST nodes. `ClangASTImporter` reads it to preserve user IDs and to search for better definitions for forcefully completed types.

## Risks
`SetIsForcefullyCompleted(bool value = true)` ignores its argument and always sets the flag true, so callers cannot clear it through that API. The union means user ID and ISA pointer cannot both be active at once. Only exact object pointer names `self` and `this` are accepted.

## Test/build signals
Signals include metadata getter/setter tests, dump formatting, importer behavior for user IDs and force-completed types, and expression tests involving `self`/`this` object pointer handling.
