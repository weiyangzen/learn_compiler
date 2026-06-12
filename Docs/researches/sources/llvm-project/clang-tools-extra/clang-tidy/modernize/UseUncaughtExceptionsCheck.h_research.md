# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseUncaughtExceptionsCheck.h

## Purpose
Declares `UseUncaughtExceptionsCheck`, the C++17 check for deprecated uncaught-exception API usage.

## Important APIs/Data Structures
The class has an inline constructor and overrides language support, matcher registration, and diagnostics.

## Control Flow
The header leaves all matching and fix-it decisions to the implementation file.

## Dependencies
Depends on `ClangTidyCheck`.

## Integration Points
Integrated as a modernize check gated to C++17.

## Risks
No options are present, so behavior is fixed for all enabled users.

## Test/Build Signals
Build/test signals are header inclusion and C++17 language gating.
