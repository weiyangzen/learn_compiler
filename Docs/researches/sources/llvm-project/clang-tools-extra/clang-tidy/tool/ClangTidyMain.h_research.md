# Research: sources/llvm-project/clang-tools-extra/clang-tidy/tool/ClangTidyMain.h

## Purpose
Declares the reusable main routine for the clang-tidy command-line tool.

## Important APIs/Data Structures
Exports a single function, `int clang::tidy::clangTidyMain(int argc, const char **argv);`, inside namespace `clang::tidy`.

## Control Flow
This header has no runtime control flow. It allows `ClangTidyToolMain.cpp` to delegate process entry to the implementation in `ClangTidyMain.cpp`.

## Dependencies
The header intentionally has no external includes beyond the include guard. It depends only on consumers knowing the `clang::tidy` namespace.

## Integration Points
Used by the executable entry-point source and linked through the `clangTidyMain` static library target. It makes the driver logic separable from the platform `main()` symbol.

## Risks
The interface is minimal. ABI or signature changes must be reflected in both the executable wrapper and CMake target users.

## Test/Build Signals
Compilation of `ClangTidyToolMain.cpp` and linkage with `clangTidyMain` validate the declaration.
