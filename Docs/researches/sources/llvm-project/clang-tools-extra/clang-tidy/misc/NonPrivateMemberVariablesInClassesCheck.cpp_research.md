# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/NonPrivateMemberVariablesInClassesCheck.cpp

## Purpose
Implements a C++ check that warns when classes or structs with behavior expose non-private member variables.

## Important APIs/Data Structures
Custom matchers detect records with methods, non-static non-implicit methods, and non-public fields. Options are `IgnoreClassesWithAllMemberVariablesBeingPublic` and `IgnorePublicMemberVariables`.

## Control Flow
The constructor reads options and `storeOptions` persists them. `registerMatchers` selects class/struct definitions with real behavior, optionally ignores all-public-data records, selects either protected-only fields or all non-private fields, and binds each interesting field. `check` emits a diagnostic naming the member and its access.

## Dependencies
Uses clang AST matchers, C++ record/field APIs, and clang-tidy option storage.

## Integration Points
Registered as `misc-non-private-member-variables-in-classes`; C++ only.

## Risks
Records with generated methods or no methods are filtered out. Option interactions can significantly reduce diagnostics and must be tested.

## Test/Build Signals
Tests should cover class versus struct defaults, public/protected/private fields, static fields, implicit methods, unions, and both options.
