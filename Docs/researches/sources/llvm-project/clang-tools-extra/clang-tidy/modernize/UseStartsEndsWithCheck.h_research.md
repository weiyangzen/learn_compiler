# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseStartsEndsWithCheck.h

## Purpose
Declares the `UseStartsEndsWithCheck` clang-tidy check for replacing roundabout prefix/suffix tests with `starts_with` or `ends_with`.

## Important APIs/Data Structures
The class derives from `ClangTidyCheck` and overrides `registerMatchers`, `check`, `isLanguageVersionSupported`, and `getCheckTraversalKind`.

## Control Flow
The header exposes only the lifecycle hooks; matcher construction and fix-it generation live in the `.cpp` implementation.

## Dependencies
Depends on `../ClangTidyCheck.h` and clang-tidy's AST matcher callback contract.

## Integration Points
Used by the modernize module registration and included by the implementation file. It enables the check for any C++ language mode and requests `TK_IgnoreUnlessSpelledInSource` traversal.

## Risks
The broad C++ enablement means the implementation must detect actual API availability, because `starts_with` and `ends_with` are not guaranteed by language version alone.

## Test/Build Signals
Build signal is successful inclusion in the modernize library. Tests should verify the traversal kind prevents implicit AST nodes from creating duplicate diagnostics.
