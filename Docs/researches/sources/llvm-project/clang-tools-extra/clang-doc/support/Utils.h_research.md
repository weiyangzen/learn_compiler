# Research: sources/llvm-project/clang-tools-extra/clang-doc/support/Utils.h

## Purpose
Declares clang-doc utility functions for path appending and default asset discovery/registration.

## Important APIs/Data Structures
Exports `appendPathNative`, `appendPathPosix`, `getHtmlFiles`, and `getMdFiles`. The asset registration functions take a `clang::doc::ClangDocContext&`.

## Control Flow
The tool obtains an asset directory path, then calls the appropriate registration helper based on output format. Generators later consume the context fields populated by the implementation.

## Dependencies
Includes `../Representation.h` for `ClangDocContext` and LLVM string/path-friendly types. The include guard name duplicates `FILE_H`, which is a naming inconsistency with `File.h`.

## Integration Points
Included by `ClangDocMain.cpp` and built into `clangDocSupport`. It bridges installed asset locations with generator resource configuration.

## Risks
The header creates a support-to-representation dependency that contradicts the support CMake comment about independence. The include guard name collision risk is low due to the longer macro, but it is incorrectly labeled and can confuse maintenance.

## Test/Build Signals
Successful compile of `ClangDocMain.cpp` verifies the public declarations. Tests should exercise the implementation through this header with synthetic asset directories.
