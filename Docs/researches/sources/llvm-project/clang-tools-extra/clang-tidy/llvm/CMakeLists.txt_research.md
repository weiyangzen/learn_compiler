# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvm/CMakeLists.txt

## Purpose
Defines the static clang-tidy module library that contains LLVM-project-specific checks.

## Important APIs/Data Structures
The main API is `add_clang_library(clangTidyLLVMModule STATIC ...)`, which lists all LLVM check implementations and module registration. It also declares link libraries, generated dependencies, and private Clang libraries.

## Control Flow
CMake configures LLVM link components, enumerates sources, links clang-tidy core, readability module, utilities, transformer support, and Clang AST/Lex/Tooling libraries.

## Dependencies
Depends on LLVM CMake macros, `omp_gen`, `ClangDriverOptions`, `clangTidy`, `clangTidyReadabilityModule`, `clangTidyUtils`, `clangTooling`, and `clangTransformer`.

## Integration Points
This is the build integration point for all `llvm-*` checks in the listed folder. Module registration in `LLVMTidyModule.cpp` depends on this target being linked.

## Risks
A check implementation can compile locally but be unavailable if it is missing from this source list. Transformer-based checks require `clangTransformer`; dropping it would break `UseNewMLIROpBuilderCheck`.

## Test/Build Signals
Build signal is successful construction of `clangTidyLLVMModule`. Individual clang-tidy tests for each `llvm-*` check validate both compilation and registration.
