# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/CMakeLists.txt

## Purpose
Defines the `clangTidyModernizeModule` static library and its build/link dependencies.

## Important APIs/data structures
Uses LLVM CMake macros `set(LLVM_LINK_COMPONENTS ...)`, `add_clang_library`, and `clang_target_link_libraries`. The source list includes the files in this work item plus many other modernize checks and `ModernizeTidyModule.cpp`.

## Control flow
CMake first declares LLVM components, then creates the static library with source files, clang-tidy utility link libraries, generation dependencies, and private clang libraries.

## Dependencies
Links LLVM `FrontendOpenMP` and `Support`; links `clangTidy`, `clangTidyReadabilityModule`, `clangTidyUtils`, and private `clangAST`, `clangASTMatchers`, `clangBasic`, `clangLex`, and `clangTooling`. Build dependencies include `omp_gen` and `ClangDriverOptions`.

## Integration points
This file is the build integration point for adding or removing modernize check implementations from the module.

## Risks
Missing a new source file prevents registration code from linking. Removing a listed source without updating module registration causes build failure. Dependency drift can hide until platform-specific builds.

## Test/build signals
The primary signal is successful CMake generation and building `clangTidyModernizeModule`. Check-level tests depend on this target being linked into clang-tidy.
