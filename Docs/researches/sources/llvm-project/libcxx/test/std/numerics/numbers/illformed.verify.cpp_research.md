# Research: sources/llvm-project/libcxx/test/std/numerics/numbers/illformed.verify.cpp

## Purpose
This file provides negative diagnostics coverage for ill-formed `<numbers>` variable-template specializations. It is part of libc++ standard conformance coverage rather than production library code, so its main job is to pin observable behavior, overload availability, diagnostics, and standard-mode constraints for the corresponding numeric facility.

## Important APIs/Data Structures
`std::numbers::*_v<T>` variable templates and verifier `expected-error` annotations Source synopsis comments mention: `Initializing the primary template is ill-formed.`.

## Control Flow
The verifier source intentionally forms invalid uses and relies on annotated diagnostics instead of runtime control flow.

## Dependencies
Includes: `<numbers>`. Lit directives: `UNSUPPORTED: c++03, c++11, c++14, c++17`.

## Integration Points
Integrates with the C++20 `<numbers>` conformance suite and standard-version feature-test coverage for mathematical constants.

## Risks
These tests are standard-mode sensitive; enabling them before C++20 or weakening verifier diagnostics can produce misleading failures. Exact hexadecimal constants guard precision but can expose platform or type-width assumptions if long double handling changes.

## Test/Build Signals
Test mode: `verify diagnostics`. Runtime `assert` calls: 0; `static_assert` calls: 0. Build gating is declared by lit directives listed above.
