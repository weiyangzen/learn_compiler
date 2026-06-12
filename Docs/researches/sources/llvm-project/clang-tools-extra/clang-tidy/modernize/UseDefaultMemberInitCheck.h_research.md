# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseDefaultMemberInitCheck.h

## Purpose
Declares the default-member-initializer modernization check.

## Important APIs/Data Structures
Stores `UseAssignment` and `IgnoreMacros`. Declares private helpers `checkDefaultInit` and `checkExistingInit` that operate on `CXXCtorInitializer`.

## Control Flow
The class is enabled for C++11 and later, uses source-spelled traversal, registers matchers, and dispatches to helper methods based on bound initializer category.

## Dependencies
Includes `../ClangTidyCheck.h`.

## Integration Points
Registered as `modernize-use-default-member-init`. The header comment defines both conversion and redundancy-removal responsibilities.

## Risks
The two helper paths have different safety criteria; future changes must avoid conflating default insertion with redundant removal.

## Test/Build Signals
Build validates callback and helper declarations. Option serialization tests should cover both private config fields.
