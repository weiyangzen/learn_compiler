# Research: sources/llvm-project/clang-tools-extra/clang-tidy/mpi/CMakeLists.txt

## Purpose
Builds the clang-tidy MPI module static library.

## Important APIs/Data Structures
Defines `LLVM_LINK_COMPONENTS`, `add_clang_library(clangTidyMPIModule STATIC ...)`, linked tidy libraries, dependencies, and private clang target libraries.

## Control Flow
CMake first declares support components, then compiles BufferDeref, TypeMismatch, and module registration sources into `clangTidyMPIModule`.

## Dependencies
Depends on LLVM Support/FrontendOpenMP, `clangTidy`, `clangTidyUtils`, generated OpenMP support, driver options, and clang AST/Analysis/Lex/Tooling/static-analyzer libraries.

## Integration Points
Integrated into the wider clang-tools-extra build as the module target consumed by clang-tidy.

## Risks
Risks include missing library dependencies when checks include Static Analyzer MPI classification or Tooling fix-it APIs.

## Test/Build Signals
Build signal is successful CMake configuration and linkage of `clangTidyMPIModule`; tests depend on the module being linked so check factories register.
