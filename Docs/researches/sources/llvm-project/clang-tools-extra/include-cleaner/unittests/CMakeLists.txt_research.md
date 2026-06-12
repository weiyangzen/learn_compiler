# Research: sources/llvm-project/clang-tools-extra/include-cleaner/unittests/CMakeLists.txt

## Purpose
This CMake file defines the include-cleaner unit-test target and wires all local test sources into LLVM's unittest infrastructure.

## Important APIs/data structures
The build declarations use `set(LLVM_LINK_COMPONENTS ...)`, `add_custom_target`, `add_unittest`, `target_include_directories`, `clang_target_link_libraries`, and `target_link_libraries`. The produced test binary is `ClangIncludeCleanerTests`, grouped under the custom target `ClangIncludeCleanerUnitTests`.

## Control flow
CMake first declares LLVM component dependencies (`Support`, `TestingSupport`), creates a grouping target, and adds all include-cleaner test `.cpp` files to one unittest executable. It then exposes `../lib` as a private include directory so tests can reach internal headers, and attaches Clang/LLVM libraries required by parsing, formatting, standard-library inclusion mapping, annotations, and test helpers.

## Dependencies
The target links against Clang AST, Basic, Frontend, Format, Lex, Serialization, `clangToolingInclusionsStdlib`, the `clangIncludeCleaner` library, `clangTesting`, `LLVMTestingAnnotations`, and `LLVMTestingSupport`.

## Integration points
This is the build integration point for `AnalysisTest.cpp`, `FindHeadersTest.cpp`, `IncludeSpellerTest.cpp`, `LocateSymbolTest.cpp`, `RecordTest.cpp`, `TypesTest.cpp`, and `WalkASTTest.cpp`. It also declares the folder metadata used by IDE generators.

## Risks
Because tests include internal headers through a private include directory, library layout changes under `include-cleaner/lib` can break the test build. Missing link libraries usually surface as unresolved symbols from `TestAST`, preprocessor recording, format, or standard-library mapping APIs.

## Test/build signals
Successful configuration creates the `ClangIncludeCleanerTests` executable. Successful build and run indicate that all include-cleaner unit-test sources compile against the current public and internal include-cleaner APIs.
