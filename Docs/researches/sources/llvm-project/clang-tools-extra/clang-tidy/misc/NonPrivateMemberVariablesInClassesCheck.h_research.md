# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/NonPrivateMemberVariablesInClassesCheck.h

## Purpose
Declares the check that discourages non-private data members in C++ classes with behavior.

## Important APIs/Data Structures
`NonPrivateMemberVariablesInClassesCheck` derives from `ClangTidyCheck`, gates to C++, overrides option storage, matcher registration, and checking. It stores two boolean option values.

## Control Flow
Options are read in the constructor and used by matcher construction to choose which records and fields are interesting.

## Dependencies
Includes the clang-tidy base class.

## Integration Points
Registered as `misc-non-private-member-variables-in-classes`.

## Risks
The check behavior is determined at matcher-registration time from option values.

## Test/Build Signals
Tests should verify option round-tripping and C++ language gating.
