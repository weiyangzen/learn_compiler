# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/NonCopyableObjectsCheck.h

## Purpose
Declares the clang-tidy check for unsafe copying or dereferencing of non-copyable object types.

## Important APIs/Data Structures
`NonCopyableObjectsCheck` derives from `ClangTidyCheck`, has an inline constructor, and overrides matcher registration and `check`.

## Control Flow
The implementation matches hard-coded unsafe type patterns and diagnoses during `check`.

## Dependencies
Includes clang-tidy base APIs.

## Integration Points
Registered by the misc module as `misc-non-copyable-objects`.

## Risks
No configuration is exposed for users to add project-specific opaque types.

## Test/Build Signals
Build should validate the override contract. Tests should focus on the hard-coded type names.
