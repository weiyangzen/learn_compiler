# Research: sources/llvm-project/clang-tools-extra/clang-tidy/openmp/CMakeLists.txt

## Purpose
Builds the OpenMP clang-tidy module static library.

## Important APIs/Data Structures
Defines `clangTidyOpenMPModule` from `ExceptionEscapeCheck.cpp`, `OpenMPTidyModule.cpp`, and `UseDefaultNoneCheck.cpp` with tidy and clang AST matcher libraries.

## Control Flow
CMake configures link components, sources, tidy utility libraries, generated `omp_gen` dependency, and private clang target libraries.

## Dependencies
Depends on LLVM Support/FrontendOpenMP and clang AST/ASTMatchers/Basic.

## Integration Points
Integration point for making OpenMP checks available to clang-tidy.

## Risks
Build risks include missing OpenMP generated dependencies or clang libraries needed by directive AST APIs.

## Test/Build Signals
Build signal is successful `clangTidyOpenMPModule` target build and check registration in clang-tidy.

## Additional scope note
For this directory, the source list and link libraries are the source of truth for whether the module can be built independently and whether its registered checks have all required clang components available.
