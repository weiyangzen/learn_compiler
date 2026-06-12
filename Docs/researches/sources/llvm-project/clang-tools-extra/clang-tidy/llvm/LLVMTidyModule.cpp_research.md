# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvm/LLVMTidyModule.cpp

## Purpose
Registers LLVM-specific clang-tidy checks and module-default options.

## Important APIs/Data Structures
Defines `LLVMModule`, an implementation of `ClangTidyModule`, with `addCheckFactories` for LLVM checks plus selected readability checks. `getModuleOptions` supplies LLVM defaults for qualified-auto and else-after-return behavior. `LLVMModuleAnchorSource` forces static linkage.

## Control Flow
At startup, `ClangTidyModuleRegistry::Add` registers the module. When clang-tidy builds enabled checks, each named factory is available under the `llvm-*` prefix. Module options are merged into default configuration for registered readability checks.

## Dependencies
Depends on clang-tidy module APIs, local check headers, and readability checks (`ElseAfterReturnCheck`, `NamespaceCommentCheck`, `QualifiedAutoCheck`).

## Integration Points
This file is the central runtime integration point for all LLVM checks in the folder. CMake must link the same implementation files that this module registers.

## Risks
Name mismatches between registration strings and documentation/tests would make checks undiscoverable. The anchor is important for static builds; removing it risks dead-stripping the registration.

## Test/Build Signals
Build signal is successful link of the LLVM module. Runtime tests should validate check names, default option values, and that each registered local check can be enabled.
