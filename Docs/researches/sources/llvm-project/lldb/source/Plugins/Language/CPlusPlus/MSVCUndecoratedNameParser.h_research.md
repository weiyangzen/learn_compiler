# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/MSVCUndecoratedNameParser.h

## Purpose
Declares the MSVC undecorated name parser and specifier data object.

## Important APIs/data structures
Defines MSVCUndecoratedNameSpecifier with GetFullName/GetBaseName and MSVCUndecoratedNameParser with constructor, GetSpecifiers, IsMSVCUndecoratedName, ExtractContextAndIdentifier, and DropScope. It stores std::vector<MSVCUndecoratedNameSpecifier> over LLVM StringRef slices.

## Control flow
No implementation flow in the header. It exposes a parsed specifier sequence and convenience static functions for callers needing context and identifier extraction.

## Dependencies
Includes llvm/ADT/ArrayRef.h and llvm/ADT/StringRef.h plus vector.

## Integration points
Provides the parser contract for MSVC-oriented C++ language/name code while keeping parsing logic in the .cpp file.

## Risks
StringRef specifiers refer to the original name storage, so callers must ensure the input string outlives parser/specifier use. API behavior depends on parser heuristics in the implementation.

## Test/build signals
Build signal is successful inclusion by parser users. Unit tests should validate lifetime-safe usage patterns and every public helper.
