# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/replace-disallow-copy-and-assign-macro.cpp

## Purpose
This file tests `modernize-replace-disallow-copy-and-assign-macro`, which replaces copy-prevention macros with explicitly deleted copy constructor and copy-assignment declarations.

## Important APIs/Data Structures
The fixtures are classes using macros such as `DISALLOW_COPY_AND_ASSIGN`, a configured alternate macro name, a macro that expands to declarations plus a finalize method, and negative macros with wrong arity or pre-expansion requirements. The important output declarations are `Type(const Type &) = delete;` and `const Type &operator=(const Type &) = delete;`.

## Control Flow
Several `RUN` lines execute the checker with default configuration and different `MacroName` options. Positive classes expect diagnostics and two replacement declarations; negative macro forms are run through `clang-tidy | count 0` to assert no warnings.

## Dependencies
The file has no external headers. It depends on preprocessor macro metadata, class context lookup, and checker configuration parsing.

## Integration Points
It integrates macro matching with class declaration rewriting and configurable checker options. It also verifies that diagnostics can name the exact macro configured by the user.

## Risks
The checker can generate invalid declarations if the macro argument is not the class name, is pre-expanded, or has the wrong number of arguments. It also risks replacing macros that intentionally expand to additional declarations or require project-specific semantics.

## Test/Build Signals
The `RUN` lines use `%check_clang_tidy` with suffixes `DEFAULT`, `DIFFERENT-NAME`, and `FINALIZE`, plus zero-output `clang-tidy` checks for unsupported macros. Passing requires exact deleted declaration fixes for the positive cases and no output for negatives.
