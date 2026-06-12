# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/queue/cmp_c++20.cc

## Purpose
This run-time c++20 test targets `queue`. Verifies C++20 comparison operators for `queue`, including synthesized `<=>` categories and concept satisfaction. It is structured as a libstdc++ testsuite case rather than production code, so the value is in the assertions and diagnostics it locks down.

## Important APIs/Data Structures
The primary subject is `std::queue` from `<queue>` or closely related standard headers. Local helper types and aliases include `E`. Key APIs exercised are three-way comparison, compile-time assertions, and runtime `VERIFY` assertions. Testsuite-specific scaffolding comes from `testsuite_hooks.h`.

## Control Flow
The file relies on top-level declarations and compile-time checks without a meaningful runtime control path. Runtime validation is assertion-heavy, with 8 `VERIFY` checks guarding expected states and values. Compile-time conformance is reinforced by 7 `static_assert` expressions.

## Dependencies
Standard-library dependencies are `<queue>`. Testsuite dependencies are `testsuite_hooks.h`. Build orchestration is controlled by DejaGnu directives: `dg-do run { target c++20 }`.

## Integration Points
This file integrates with the libstdc++ testsuite harness for `queue` and validates observable behavior through either `VERIFY`, `static_assert`, or expected diagnostics.

## Risks
The main regression risk is that a future libstdc++ change could preserve the surface API of `queue` while subtly changing constructor selection, ordering, iterator safety, or exception behavior. Because many checks are example-based, edge cases outside the concrete values used here can still escape unless covered by neighboring tests.

## Test/Build Signals
DejaGnu treats this as a run-time case in c++20. The file contains 8 `VERIFY` checks, 7 `static_assert` checks, 0 expected warning markers, and 0 expected error markers. Debug mode required: no. Expected failure: no.
