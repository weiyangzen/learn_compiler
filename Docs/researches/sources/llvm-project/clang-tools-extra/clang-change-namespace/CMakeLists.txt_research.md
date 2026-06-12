# Research: sources/llvm-project/clang-tools-extra/clang-change-namespace/CMakeLists.txt

## Purpose
This CMake file builds the `clangChangeNamespace` static library and adds its tool subdirectory.

## Important APIs/data structures
It sets LLVM link components to `FrontendOpenMP` and `Support`, declares `clangChangeNamespace` from `ChangeNamespace.cpp`, depends on `omp_gen` and `ClangDriverOptions`, and links Clang AST, matchers, basic, format, frontend, lex, serialization, and tooling libraries.

## Control flow
CMake declares the library target, links private Clang dependencies, and descends into the `tool` subdirectory.

## Dependencies
It depends on generated OpenMP support, Clang driver options, and multiple Clang frontend/tooling libraries.

## Integration points
The library supports the clang-change-namespace command-line tool built in the child directory.

## Risks
Generated dependency ordering matters for OpenMP and driver options. The library has broad Clang dependencies, so build configuration changes can expose missing link components.

## Test/build signals
Successful configuration and build produce `clangChangeNamespace` and enable its tool target.
