# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/CppCoreGuidelinesTidyModule.cpp

## Purpose
Defines the clang-tidy module for C++ Core Guidelines checks.

## Important APIs/data structures
Contains `CppCoreGuidelinesModule`, `addCheckFactories()`, module option defaults, `ClangTidyModuleRegistry::Add`, and `CppCoreGuidelinesModuleAnchorSource`.

## Control flow
Static registration creates `cppcoreguidelines-module`; factory setup registers local checks from this subset and aliases to checks in bugprone, misc, modernize, performance, and readability. Module options set one default for the non-private-member-variables alias.

## Dependencies
Includes clang-tidy module infrastructure and many check headers, including all listed cppcoreguidelines headers.

## Integration points
Connects listed checks such as `InitVariablesCheck`, `MacroUsageCheck`, `MissingStdForwardCheck`, and `NoSuspendWithLockCheck` to user-facing check names.

## Risks
Registration names are stable public API; mismatches between CMake source lists and registered classes lead to build or runtime discovery failures.

## Test/build signals
Tests should verify module registration, check listing, and default module option propagation.
