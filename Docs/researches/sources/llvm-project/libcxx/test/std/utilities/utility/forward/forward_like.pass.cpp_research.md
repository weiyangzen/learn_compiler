# Research: sources/llvm-project/libcxx/test/std/utilities/utility/forward/forward_like.pass.cpp

## Purpose
This libc++ conformance test checks C++23 std::forward_like cvref propagation. It exercises the standard library behavior with compile-time assertions, runtime assertions, or both.test forward_like.

## Important APIs/Data Structures
The principal APIs and standard-library entities exercised are `std::declval`, `std::forward_like`, `std::move`. Local helper types, aliases, or fixtures visible in this file are `U`, `type`, `NoCtorCopyMove`, `CU`, `T`, `CT`. These entities form the assertions for std::forward_like cvref propagation.

## Control Flow
The file is a runtime/compile pass test. Control flow centers on `test`, `main`. It drives compile-time `static_assert` checks, runtime `assert` checks, constexpr evaluation paths.

## Dependencies
standard/library headers: `<cassert>`, `<type_traits>`, `<utility>`.

## Integration Points
Integrates with the core forwarding utility tests that many libc++ templates depend on for value-category preservation.

## Risks
Lit feature annotations control where the test runs, so stale annotations can hide regressions or create false failures on unsupported modes; Runtime and constexpr paths must stay equivalent so the test does not validate only one evaluation mode.

## Test/Build Signals
normal `.pass.cpp` lit test: compile and execute unless lit annotations restrict it; uses compile-time assertions; uses runtime assertions; lit annotations include UNSUPPORTED: c++03, c++11, c++14, c++17, c++20.
