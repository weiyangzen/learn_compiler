# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/StaticAccessedThroughInstanceCheck.h

## Purpose
Declares the check that rewrites static member access through instances to qualified-id access.

## Important APIs/Data Structures
The class derives from `ClangTidyCheck`, supports C++ only, stores options, registers matchers, checks matches, and uses source-spelled traversal. Private option: `NameSpecifierNestingThreshold`.

## Control Flow
The constructor reads the nesting threshold; the implementation uses it to decide whether to attach automatic fix-its.

## Dependencies
Includes the clang-tidy base check header.

## Integration Points
Registered as `readability-static-accessed-through-instance`.

## Risks
The threshold is user-visible behavior. Source-spelled traversal is important for stable replacement ranges.

## Test/Build Signals
Tests should verify option storage, C++ gating, and traversal-sensitive member expressions.
