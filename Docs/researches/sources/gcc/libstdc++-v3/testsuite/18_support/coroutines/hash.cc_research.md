# Research: sources/gcc/libstdc++-v3/testsuite/18_support/coroutines/hash.cc

## Purpose
This runtime test checks that `std::hash<std::noop_coroutine_handle>` is available and produces a value consistent with hashing the corresponding `std::coroutine_handle<>`.

## Important APIs/Data Structures
Important APIs are `std::noop_coroutine()`, `std::hash<std::noop_coroutine_handle>`, `std::hash<std::coroutine_handle<>>`, and the `VERIFY` macro.

## Control Flow
The test obtains a noop coroutine handle, hashes it through both specializations, and verifies the values match. `main()` simply runs the helper.

## Dependencies
Dependencies are `<coroutine>` and `<testsuite_hooks.h>` under C++20 mode.

## Integration Points
It covers the hashing support promised for coroutine handles and their noop specialization.

## Risks
It checks consistency, not hash quality or collision behavior.

## Test/Build Signals
Run signal: // { dg-do run { target c++20 } }.
