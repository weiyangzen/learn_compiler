# Research: sources/llvm-project/libcxx/test/std/atomics/atomics.types.generic/trivially_copyable.verify.cpp

## Purpose
This negative libc++ conformance test verifies that `std::atomic<T>` rejects a non-trivially-copyable `T`. It constructs `std::atomic<NotTriviallyCopyable>` and expects the implementation diagnostic that the atomic element type must be trivially copyable.

## Important APIs/Data Structures
The central API is `std::atomic<T>`. The helper type `NotTriviallyCopyable` has an explicit constructor and user-provided copy constructor, making it non-trivially-copyable for the constraint being tested.

## Control Flow
`f()` creates a `NotTriviallyCopyable` value, then attempts to initialize `std::atomic<NotTriviallyCopyable>`. The test is successful only when compilation fails at that point with the annotated `expected-error`.

## Dependencies
The file includes only `<atomic>`. It depends on the libc++ verify-test runner to interpret `expected-error` comments.

## Integration Points
This test integrates with libc++'s compile-fail test suite for atomics generic type requirements. It guards the library constraint that prevents unsupported object representations from entering `std::atomic`.

## Risks
The expected diagnostic string is implementation-specific, so wording changes in libc++ can require test maintenance. A compiler accepting the code would indicate a serious constraints regression.

## Test/Build Signals
This is a `.verify.cpp` test. Passing means the compiler emits the expected error; it is not a runtime executable.
