# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/TidyProviderTests.cpp

## Purpose
This file tests clangd's clang-tidy provider behavior. It covers nested `.clang-tidy` discovery and classification of valid or fast tidy checks.

## Important APIs/Data Structures
The tested APIs include `provideClangTidyFiles`, `isFastTidyCheck`, and `isValidCheck`. Test data uses a temporary directory fixture, `testPath`, and small `.clang-tidy` YAML snippets with `Checks` settings.

## Control Flow
`NestedDirectories` creates a temporary directory tree with clang-tidy config files and asks the provider for settings at different file paths. The remaining tests call classification helpers directly with known check names and verify boolean results.

## Dependencies
It depends on `Feature.h`, `TestFS.h`, `TidyProvider.h`, LLVM testing support helpers for temporary directories, and gtest. It touches the real temporary filesystem for config-discovery coverage.

## Integration Points
The provider integrates filesystem config lookup with clangd diagnostics/configuration for clang-tidy checks. The check classification helpers affect whether tidy diagnostics are considered valid and suitable for fast interactive use.

## Risks
The tests are sensitive to clang-tidy check naming, provider search semantics, filesystem cleanup, and config parser behavior. New checks or renamed checks may require expected values to be updated.

## Test/Build Signals
Signals are `TidyProvider.NestedDirectories`, `IsFastTidyCheck`, and `IsValidCheck` passing. Failures point to changed config discovery, temporary path handling, or tidy check classification.
