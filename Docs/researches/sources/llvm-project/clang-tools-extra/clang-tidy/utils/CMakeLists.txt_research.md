# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/CMakeLists.txt

## Purpose
Builds the `clangTidyUtils` static library containing shared helper code used by clang-tidy checks.

## Important APIs/Data Structures
Defines `LLVM_LINK_COMPONENTS`, `add_clang_library(clangTidyUtils STATIC ...)`, its source list, link libraries, dependencies, and Clang private target link libraries.

## Control Flow
CMake collects utility `.cpp` sources, links them against `clangTidy`, adds generated dependencies, and attaches Clang libraries such as AST, ASTMatchers, Basic, Lex, Sema, Tooling, and Transformer.

## Dependencies
Depends on LLVM `FrontendOpenMP` and `Support`, `clangTidy`, `omp_gen`, `ClangDriverOptions`, and the listed Clang libraries.

## Integration Points
This target is linked by clang-tidy check libraries that reuse utility helpers. It is the build aggregation point for the listed utility implementation files and other utility files outside this work item.

## Risks
The source list must stay synchronized with utility files. Missing libraries can surface as link failures when utility code uses new Clang APIs.

## Test/Build Signals
Successful build of `clangTidyUtils` is the primary signal. Downstream check builds and tests validate that utility symbols are available.
