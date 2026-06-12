# Research: sources/llvm-project/libcxx/test/std/utilities/utility/as_const/as_const.compile.fail.cpp

## Purpose
This negative compile test checks that std::as_const rejects rvalue arguments. Its value is the failure mode rather than runtime behavior.template <class T> constexpr add_const<T>& as_const(T& t) noexcept; // C++17 template <class T> add_const<T>& as_const(const T&&) = delete; // C++17.

## Important APIs/Data Structures
The principal APIs and standard-library entities exercised are `std::as_const`. Local helper types, aliases, or fixtures visible in this file are `T`, `S`. These entities form the assertions for std::as_const cv-preserving utility.

## Control Flow
The file is a compile-fail test. Control flow centers on `main`. It drives constexpr evaluation paths.

## Dependencies
standard/library headers: `<utility>`.

## Integration Points
Integrates with the `<utility>` conformance tests for low-level vocabulary functions used throughout libc++ headers.

## Risks
Diagnostic wording and overload participation can change; expected-error annotations must track intended rejection without overfitting unrelated compiler messages; Lit feature annotations control where the test runs, so stale annotations can hide regressions or create false failures on unsupported modes.

## Test/Build Signals
compile-fail test: successful rejection is the pass condition; lit annotations include UNSUPPORTED: c++03, c++11, c++14.
