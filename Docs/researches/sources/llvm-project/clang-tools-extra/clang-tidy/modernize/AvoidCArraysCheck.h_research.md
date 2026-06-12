# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/AvoidCArraysCheck.h

## Purpose
Declares the `modernize-avoid-c-arrays` check, which finds C-style arrays in C++ code.

## Important APIs/data structures
`AvoidCArraysCheck` derives from `ClangTidyCheck` and overrides matcher registration, checking, option storage, language support, and traversal kind. It stores a `const bool AllowStringArrays`.

## Control flow
The class is enabled for C++11 and later. The implementation uses the stored option to decide whether string literal character arrays are ignored.

## Dependencies
Depends on clang-tidy base APIs. The implementation supplies all AST matcher details.

## Integration points
Modernize module registration instantiates this class. Configuration uses the `AllowStringArrays` option.

## Risks
The C++11 gate is part of user-visible behavior; changing recommended replacement types may require revisiting it.

## Test/build signals
Header build validates override compatibility. Tests should verify option serialization and traversal ignoring implicit nodes.
