# Research: sources/llvm-project/clang-tools-extra/clang-tidy/concurrency/CMakeLists.txt

## Purpose
Builds the static clang-tidy concurrency module library.

## Important APIs/data structures
Uses `add_clang_library(clangTidyConcurrencyModule STATIC ...)`, link library lists, dependencies, and private clang target links.

## Control flow
CMake compiles `ConcurrencyTidyModule.cpp`, `MtUnsafeCheck.cpp`, and `ThreadCanceltypeAsynchronousCheck.cpp`, links clang-tidy utilities, and adds AST/analysis/matcher/serialization/tooling dependencies.

## Dependencies
Depends on FrontendOpenMP, Support, clangTidy, clangTidyUtils, `ClangDriverOptions`, and several clang libraries.

## Integration points
Provides the build container for the concurrency module registered by `ConcurrencyTidyModule.cpp`.

## Risks
Adding new concurrency checks requires updating this file and the module registration source together; stale dependencies can surface as link failures.

## Test/build signals
The primary signal is successful build of `clangTidyConcurrencyModule`; clang-tidy tests should load `concurrency-*` checks.

## Additional scope note
For this directory, the source list and link libraries are the source of truth for whether the module can be built independently and whether its registered checks have all required clang components available.
