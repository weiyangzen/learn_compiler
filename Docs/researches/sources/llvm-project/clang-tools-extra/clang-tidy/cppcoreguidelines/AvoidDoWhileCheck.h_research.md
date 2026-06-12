# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/AvoidDoWhileCheck.h

## Purpose
Declares the C++ check that discourages `do while` loops.

## Important APIs/data structures
Stores `IgnoreMacros`, gates on C++, and overrides option storage, matcher registration, and diagnostics.

## Control flow
The constructor reads the macro-suppression option consumed by the implementation.

## Dependencies
Depends on clang-tidy base APIs.

## Integration points
Included by implementation and module registration.

## Risks
The member is mutable in type but only option-initialized; behavior is entirely option-driven.

## Test/build signals
Tests should verify default and `IgnoreMacros=true` behavior.

## Additional scope note
The only state is macro suppression, reflecting that the main practical distinction for this syntactic rule is handwritten loops versus macro idioms such as single-statement wrappers. The API also makes clear that no fix-it is promised, so consumers should treat this as a diagnostic-only readability rule.
