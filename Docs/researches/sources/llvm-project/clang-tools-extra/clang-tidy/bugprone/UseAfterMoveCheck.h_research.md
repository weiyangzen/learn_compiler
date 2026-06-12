# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UseAfterMoveCheck.h

## Purpose
Declares the C++11 use-after-move clang-tidy check.

## Important APIs/data structures
Stores `InvalidationFunctions` and `ReinitializationFunctions`, gates on C++11, and overrides option storage, matcher registration, and diagnostics.

## Control flow
Construction loads the configured function-name regex lists used by the implementation to augment `std::move`/`std::forward` and reinitialization recognition.

## Dependencies
Depends on clang-tidy base APIs.

## Integration points
Included by the implementation; registration is not in this file list.

## Risks
The option vectors feed regex matchers, so invalid or overly broad patterns can substantially change diagnostic behavior.

## Test/build signals
Build verifies the check interface; tests should cover option serialization and custom function behavior.

## Additional scope note
The option vectors are extension points for project-specific move-like and reset-like APIs; the header therefore defines how users customize an otherwise CFG-heavy implementation.
