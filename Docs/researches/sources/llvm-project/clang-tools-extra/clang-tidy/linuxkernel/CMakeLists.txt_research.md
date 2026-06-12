# Research: sources/llvm-project/clang-tools-extra/clang-tidy/linuxkernel/CMakeLists.txt

## Purpose
Defines the build target for the Linux kernel clang-tidy module.

## Important APIs/Data Structures
The central API is `add_clang_library(clangTidyLinuxKernelModule STATIC ...)`. It lists `LinuxKernelTidyModule.cpp` and `MustCheckErrsCheck.cpp`, declares link libraries, dependencies, and target link libraries.

## Control Flow
CMake first sets LLVM link components, creates the static module library, adds clang-tidy support libraries and generated dependencies, then links Clang AST, ASTMatchers, Basic, and Lex privately.

## Dependencies
Depends on LLVM CMake helpers, `omp_gen`, `ClangDriverOptions`, `clangTidy`, `clangTidyUtils`, and Clang frontend libraries needed by matcher-based checks.

## Integration Points
Integrated into the larger clang-tools-extra build by adding a static module library that provides the Linux kernel check registration anchor.

## Risks
Omitting a source file or link library would either hide a check from the module or fail the build. The module currently has one check, so source-list drift is easy to miss if a new check is added without updating this file.

## Test/Build Signals
Build signal is successful construction of `clangTidyLinuxKernelModule`. Tests for `linuxkernel-must-check-errs` indirectly validate that this target is present and linked.
