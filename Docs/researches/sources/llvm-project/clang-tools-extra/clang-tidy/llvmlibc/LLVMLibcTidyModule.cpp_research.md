# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvmlibc/LLVMLibcTidyModule.cpp

## Purpose
Registers clang-tidy checks that enforce LLVM libc project rules.

## Important APIs/Data Structures
Defines `LLVMLibcModule`, overrides `addCheckFactories`, registers `CalleeNamespaceCheck`, `ImplementationInNamespaceCheck`, `InlineFunctionDeclCheck`, and `RestrictSystemLibcHeadersCheck`, and declares `LLVMLibcModuleAnchorSource`.

## Control Flow
Static module registration adds the module to clang-tidy. At runtime, enabled `llvmlibc-*` check names resolve to the factories declared here.

## Dependencies
Depends on clang-tidy module APIs and the four local check headers.

## Integration Points
This file connects the llvmlibc CMake library to clang-tidy's runtime registry. The anchor prevents static-link dead stripping.

## Risks
Check-name typos or missing registrations would make a compiled check unusable. Removing the anchor risks losing the module in static builds.

## Test/Build Signals
Build signal is successful module linkage. Runtime tests should confirm all four check names are accepted by clang-tidy.
