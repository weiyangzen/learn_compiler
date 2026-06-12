# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseDesignatedInitializersCheck.h

## Purpose
Declares the designated-initializer modernization check.

## Important APIs/Data Structures
Stores five booleans controlling aggregate size, POD restriction, macro handling, and strict C/C++ standard compliance.

## Control Flow
The check registers matchers, processes matches, stores options, uses source-spelled traversal, and has custom language support logic for C++20, C99, and non-strict extension modes.

## Dependencies
Includes `../ClangTidyCheck.h`.

## Integration Points
Registered as `modernize-use-designated-initializers`. The header documentation states the aggregate initializer target.

## Risks
Language gating is option-dependent, so constructor option parsing must happen before `isLanguageVersionSupported` decisions are meaningful.

## Test/Build Signals
Tests should validate each option’s effect and the C/C++ standard compliance matrix.
