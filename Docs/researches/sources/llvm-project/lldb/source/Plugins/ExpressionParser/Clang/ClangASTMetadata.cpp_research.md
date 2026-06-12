# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangASTMetadata.cpp

## Purpose
`ClangASTMetadata.cpp` implements small behavior for metadata attached to Clang declarations/types in LLDB expression parsing and type-system code.

## Important APIs and Data Structures
It defines `GetIsDynamicCXXType()`, `SetIsDynamicCXXType()`, and `Dump()`. The dynamic-C++ flag is encoded as a two-bit tri-state: unknown, false, or true. `Dump()` prints user ID, Objective-C ISA pointer, object pointer name, and dynamic-C++ state.

## Control flow
Dynamic-CXX getters/setters translate between `std::optional<bool>` and compact bitfield storage. `Dump()` checks each optional metadata field and writes present values to an LLDB `Stream`.

## Dependencies
The implementation depends on `ClangASTMetadata.h`, LLDB `Stream`, LLDB invalid UID constants, and LLVM unreachable handling.

## Integration points
`ClangASTImporter` queries metadata while importing declarations, and type-system/debug-info code can attach user IDs, ISA pointers, object-pointer names, force-completion state, and dynamic-CXX information to declarations.

## Risks
The compact bit encoding must stay synchronized with getter/setter logic. `Dump()` assumes a non-null stream from callers. Metadata union fields are mutually exclusive between user ID and ISA pointer.

## Test/build signals
Signals include metadata dump output, importer logs showing metadata user IDs, and tests involving dynamic C++ type recognition, Objective-C object metadata, and forcefully completed declarations.
