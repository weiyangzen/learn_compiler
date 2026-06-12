# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/StaticAssertCheck.h

## Purpose
Declares the check that suggests `static_assert` for compile-time `assert` conditions.

## Important APIs/Data Structures
`StaticAssertCheck` derives from `ClangTidyCheck`, gates support to C++11 or C11, overrides matcher registration and `check`, and declares private `getLastParenLoc`.

## Control Flow
The implementation matches assert-expanded control flow, then uses `getLastParenLoc` to compute safe fix-it insertion points.

## Dependencies
Includes clang-tidy base APIs, LLVM `StringRef`, and string support.

## Integration Points
Registered as `misc-static-assert` in the misc module.

## Risks
The helper relies on raw source lexing from a macro call location, so source availability matters.

## Test/Build Signals
Tests should cover language gating and fix-it generation.
