# Research: sources/llvm-project/compiler-rt/lib/orc/tests/unit/error_test.cpp

## Purpose
This unit test validates ORC runtime error-handling primitives adapted from LLVM Support: `Error`, `Expected<T>`, `StringError`, `ErrorAsOutParameter`, RTTI-based error casting, and `cantFail`.

## Important APIs/Data Structures
The file defines local `CustomError` and `CustomSubError` classes using `RTTIExtends`. It exercises `make_error`, `consumeError`, `error_cast`, `Error::isA<T>`, `Expected<T>`, `Expected<T&>`, and covariance from derived to base pointer/smart-pointer expected values.

## Control Flow
Tests cover success construction, explicit consumption, unchecked-destruction death paths, checked-but-unhandled death paths, RTTI casts, out-parameter checked-state transitions, success/failure `Expected` access, and `cantFail` success/death behavior. Death tests are central because these types enforce explicit checking.

## Dependencies
The file depends only on `error.h` and GoogleTest. It indirectly relies on the ORC RTTI implementation used by `ErrorInfoBase`.

## Integration Points
These tests protect the semantics expected by wrapper-function serialization and ORC runtime APIs that return `Error` or `Expected<T>`. The checked-state rules are part of the user-visible contract for all runtime error paths.

## Risks
False negatives are possible if death tests are disabled by build configuration. The tests also assume exact abort-message substrings, so diagnostics changes can break tests without changing behavior.

## Test/Build Signals
Successful build requires gtest death-test support and assertions/checking in the error implementation. Failures here indicate regressions in error ownership, checked-state tracking, RTTI matching, or `Expected` value/error invariants.
