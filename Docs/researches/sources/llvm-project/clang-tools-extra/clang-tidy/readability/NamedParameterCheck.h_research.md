# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/NamedParameterCheck.h

## Purpose
Declares the readability check requiring function parameters to be named.

## Important APIs/Data Structures
`NamedParameterCheck` derives from `ClangTidyCheck`, stores the `InsertPlainNamesInForwardDecls` option, and overrides matcher registration, checking, option storage, and source-spelled traversal.

## Control Flow
The constructor initializes the option. The implementation matches function declarations, filters unsupported cases, and inserts names or comments at parameter locations.

## Dependencies
Depends on `../ClangTidyCheck.h`.

## Integration Points
Implemented in `NamedParameterCheck.cpp`; registered by the readability module. The comments cite the Google C++ Style Guide and cpplint compatibility.

## Risks
The only option changes fix-it spelling, so behavior and documentation need to remain aligned with implementation defaults.

## Test/Build Signals
Build validates overrides and option storage. Tests should cover option round-tripping and source-spelled traversal.
