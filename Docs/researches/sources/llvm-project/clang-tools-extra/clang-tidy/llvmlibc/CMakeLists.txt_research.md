# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvmlibc/CMakeLists.txt

## Purpose
Defines the build target for LLVM libc-specific clang-tidy checks.

## Important APIs/Data Structures
The main API is `add_clang_library(clangTidyLLVMLibcModule STATIC ...)` listing the llvmlibc check implementations and module file. It links clang-tidy core, portability module, utilities, and Clang AST/Lex/Tooling libraries.

## Control Flow
CMake sets LLVM components, creates the static module library, adds generated dependencies, then attaches private Clang libraries needed by AST matcher and preprocessor checks.

## Dependencies
Depends on LLVM CMake infrastructure, `omp_gen`, `ClangDriverOptions`, `clangTidy`, `clangTidyPortabilityModule`, `clangTidyUtils`, and Clang frontend libraries.

## Integration Points
This is the build integration point for checks registered by `LLVMLibcTidyModule.cpp`.

## Risks
Missing the portability module would break the restricted-includes subclass. Source-list drift can make a registered check fail to link or a new implementation remain unregistered.

## Test/Build Signals
Build signal is successful construction of `clangTidyLLVMLibcModule`. Tests for all `llvmlibc-*` checks validate that this target is present.
