# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/CMakeLists.txt

## Purpose
Builds the static clang-tidy C++ Core Guidelines module library.

## Important APIs/data structures
Uses `add_clang_library(clangTidyCppCoreGuidelinesModule STATIC ...)`, link libraries, dependencies, and private clang target links.

## Control flow
CMake compiles this subset's checks plus other cppcoreguidelines sources, links related tidy modules and utilities, and adds clang AST/analysis/matcher/serialization/tooling libraries.

## Dependencies
Depends on FrontendOpenMP, Support, clangTidy, bugprone/misc/modernize/performance/readability modules, clangTidyUtils, `omp_gen`, and `ClangDriverOptions`.

## Integration points
This file is the build surface that makes `CppCoreGuidelinesTidyModule.cpp` and its registered checks available.

## Risks
Adding/removing check implementation files must stay synchronized with module registration; missing linked modules break aliases to non-local checks.

## Test/build signals
Successful library build and clang-tidy discovery of `cppcoreguidelines-*` checks are the main signals.

## Additional scope note
For this directory, the source list and link libraries are the source of truth for whether the module can be built independently and whether its registered checks have all required clang components available.
