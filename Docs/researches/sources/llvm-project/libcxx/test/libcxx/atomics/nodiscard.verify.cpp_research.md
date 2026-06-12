# Research: sources/llvm-project/libcxx/test/libcxx/atomics/nodiscard.verify.cpp

## Purpose
Checks that libc++ atomic APIs whose return values matter are annotated `[[nodiscard]]`.

## Important APIs/Data Structures
Exercises `std::atomic_ref` APIs in C++20+, optional `atomic_ref::address` in C++26, atomic `load`, `atomic_is_lock_free`, `atomic_load`, and `atomic_load_explicit` for volatile and non-volatile atomics.

## Control Flow
Function `test` deliberately discards return values and relies on `expected-warning` annotations. Standard-version guards select newer APIs.

## Dependencies
Includes `<atomic>` and `test_macros.h`.

## Integration Points
Connects libc++ declarations to compiler warning behavior so ignored atomic observations are surfaced to users.

## Risks
Compiler warning wording and standard-version availability affect expectations. Mutating operations without return values are outside scope.

## Test/Build Signals
Verify mode must emit `ignoring return value of function declared with nodiscard attribute` for each annotated discarded call.
