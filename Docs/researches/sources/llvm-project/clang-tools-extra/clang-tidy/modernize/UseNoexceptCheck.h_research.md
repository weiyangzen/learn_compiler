# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseNoexceptCheck.h

## Purpose
Declares the dynamic-exception-specification modernization check.

## Important APIs/Data Structures
Stores `NoexceptMacro` and `UseNoexceptFalse`. Overrides option storage, matcher registration, and checking.

## Control Flow
Enabled in C++11 and later, the check uses matchers to find deprecated exception specifications and implementation logic to decide replacement spelling.

## Dependencies
Includes `../ClangTidyCheck.h`.

## Integration Points
Registered as `modernize-use-noexcept`. The header examples describe converting `throw()` and `throw(int)`.

## Risks
The header example shows one possible output, but actual output depends on options and function kind.

## Test/Build Signals
Build validates option-backed member declarations. Tests should verify option serialization and documented examples.
