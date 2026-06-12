# Research: sources/llvm-project/clang-tools-extra/unittests/clang-include-fixer/find-all-symbols/CMakeLists.txt

## Purpose

This CMake file defines the `FindAllSymbolsTests` unit test target for clang-include-fixer's symbol collection subsystem.

## Important APIs and Data Structures

- `LLVM_LINK_COMPONENTS` includes `FrontendOpenMP` and `Support`.
- `INCLUDE_FIXER_SOURCE_DIR` resolves to the production `clang-include-fixer/find-all-symbols` directory.
- `add_extra_unittest(FindAllSymbolsTests FindAllSymbolsTests.cpp)` creates the test target.
- `clang_target_link_libraries` links AST, ASTMatchers, Basic, Frontend, Lex, Serialization, and Tooling libraries.
- `target_link_libraries` links the `findAllSymbols` production library.

## Control Flow

CMake sets link components, adds the production include directory, declares the unittest executable, and attaches the required Clang and find-all-symbols libraries.

## Dependencies

The target depends on Clang frontend and AST infrastructure, the `findAllSymbols` library, and LLVM support components.

## Integration Points

This file is the build hook that lets the nested `FindAllSymbolsTests.cpp` compile independently from the broader include-fixer tests while still being reached from the parent `add_subdirectory`.

## Risks

If production symbol collection headers move or library names change, this target will fail at configure or link time. The explicit library list must stay aligned with APIs used by the test file and production library.

## Test and Build Signals

Successful build produces the `FindAllSymbolsTests` executable. Link failures would indicate missing Clang or `findAllSymbols` dependencies.
