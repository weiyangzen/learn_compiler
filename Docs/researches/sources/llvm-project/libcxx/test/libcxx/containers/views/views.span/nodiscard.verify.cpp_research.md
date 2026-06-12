# Research: sources/llvm-project/libcxx/test/libcxx/containers/views/views.span/nodiscard.verify.cpp

## Purpose
Verifies libc++ nodiscard annotations on `std::span` observers and accessors by intentionally ignoring return values.

## Important APIs/Data Structures
Important APIs and data structures include `std::span`, `std::as_bytes`, `std::as_writable_bytes`. Backing arrays or ranges are used only to create spans with known sizes.

## Control Flow
Control flow is compile-time diagnostic driven: expressions are evaluated only far enough for the compiler to warn that nodiscard results are ignored.

## Dependencies
Depends on `<span>`, `"test_macros.h"` and the libc++ assertion harness when runtime hardening is tested.

## Integration Points
The file sits in libc++ span tests and is selected by lit only for dialects and hardening modes in its directives. It complements standard conformance tests by checking libc++ implementation assertions and diagnostics.

## Risks
The tests are intentionally implementation-sensitive: diagnostic strings, hardening mode availability, and static-vs-dynamic extent wording can change independently of the C++ standard. Runtime cases also must avoid compile-time constraints that would prevent the assertion path from being tested.

## Test/Build Signals
This is a clang verify-style negative test; expected diagnostics in comments are the success condition. Lit directives present: REQUIRES: std-at-least-c++20.
