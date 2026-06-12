# Research: sources/llvm-project/clang-tools-extra/clang-doc/support/File.h

## Purpose
Declares clang-doc file I/O support utilities for copying a file into an output directory and computing a relative path between two directory paths.

## Important APIs/Data Structures
The header declares `copyFile` returning `llvm::Error` and `computeRelativePath` returning `llvm::SmallString<128>`. Both take `llvm::StringRef` inputs.

## Control Flow
Consumers call these functions from generation/resource code. Implementation details live in `File.cpp`, keeping the header as a small utility contract.

## Dependencies
Depends only on LLVM `SmallString` and `Error` headers. It is isolated from clang-doc representation and Clang AST APIs.

## Integration Points
Part of the `clangDocSupport` static library. It can be used by generators or tool code that need deterministic asset placement and relative path construction.

## Risks
The API names do not encode whether paths should be directories or files beyond parameter names. Callers must normalize path styles if they expect portable comparisons.

## Test/Build Signals
Header compile signal is inclusion in support library and consumers. Behavioral tests should target the `File.cpp` implementation through this public contract.
