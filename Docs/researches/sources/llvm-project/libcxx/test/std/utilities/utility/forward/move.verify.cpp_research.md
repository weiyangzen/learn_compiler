# Research: sources/llvm-project/libcxx/test/std/utilities/utility/forward/move.verify.cpp

## Purpose
This negative libc++ conformance test checks diagnostics for invalid std::move use. It is intended to compile under the lit verify harness and confirm that rejected uses produce the expected diagnostics.This test should pass in C++03 with Clang extensions because Clang does not implicitly delete the copy constructor when move constructors are defaulted using extensions. test move expected-error@+1 {{ca.

## Important APIs/Data Structures
The principal APIs and standard-library entities exercised are `std::move`. Local helper types, aliases, or fixtures visible in this file are `move_only`. These entities form the assertions for std::forward/std::move forwarding utilities.

## Control Flow
The file is a negative verify test. Control flow centers on `source`, `test`, `main`. It drives negative compile diagnostics.

## Dependencies
standard/library headers: `<utility>`, `<cassert>`.

## Integration Points
Integrates with the core forwarding utility tests that many libc++ templates depend on for value-category preservation.

## Risks
Diagnostic wording and overload participation can change; expected-error annotations must track intended rejection without overfitting unrelated compiler messages; Lit feature annotations control where the test runs, so stale annotations can hide regressions or create false failures on unsupported modes.

## Test/Build Signals
lit `verify` test: expected diagnostics are part of the pass condition; contains `expected-error` annotations; lit annotations include XFAIL: c++03.
