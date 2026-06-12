# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-equals-delete.cpp

## Purpose
This baseline test validates `modernize-use-equals-delete` for old-style private, unimplemented, defaulted, or already-deleted functions.

## Important APIs/Data Structures
The fixtures include positive and negative classes for private special members, templates, inline/out-of-line members, abstract members, public/protected/private deleted functions, overload interactions, and macro idioms like `DISALLOW_COPY_AND_ASSIGN`.

## Control Flow
The single `%check_clang_tidy` run checks diagnostics and fix-its. Positive private special members are rewritten with `= delete`; already-deleted private/protected members receive diagnostics suggesting public visibility.

## Dependencies
The file depends on Clang access-control modeling, special-member recognition, function-overload analysis, macro source locations, and the clang-tidy/FileCheck test harness.

## Integration Points
It integrates with the check's handling of constructors, destructors, assignment operators, ordinary deleted functions, templates, namespaces, and macro-generated declarations.

## Risks
Risks include deleting the wrong overload, changing public API shape incorrectly, warning on merely undeclared implementations, or failing to distinguish special members from unrelated private functions.

## Test/Build Signals
Passing requires all expected warnings, correct `= delete` rewrites, no warnings on public/protected negative cases, and stable behavior for template instantiations and overload edge cases.
