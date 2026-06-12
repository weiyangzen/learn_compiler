# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-nodiscard-clang-unused.cpp

## Purpose
This focused test verifies `modernize-use-nodiscard` when the configured replacement spelling is `[[clang::warn_unused_result]]`.

## Important APIs/Data Structures
Class `Foo` contains four simple `const` boolean member functions with value-like parameters. They are canonical positive candidates for the check.

## Control Flow
The `RUN` line passes `ReplacementString: '[[clang::warn_unused_result]]'`. Each function declaration has a corresponding warning and fix inserting the configured attribute before the return type.

## Dependencies
It depends on clang-tidy option parsing and Clang attribute spelling support in diagnostics and fixes.

## Integration Points
The file validates that replacement strings flow from check configuration into both messages and fix-it text.

## Risks
The risks are escaping or formatting the attribute incorrectly, ignoring the configured replacement, or inserting the attribute in an invalid location.

## Test/Build Signals
Passing requires four warnings and four exact replacements using `[[clang::warn_unused_result]]`.
