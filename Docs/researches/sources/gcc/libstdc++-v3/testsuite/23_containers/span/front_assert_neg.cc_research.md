# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/span/front_assert_neg.cc

## Purpose
This run-time c++20 test targets `span`. Negative test that ensures `std::span` rejects invalid construction or out-of-bounds element/slicing operations. It is structured as a libstdc++ testsuite case rather than production code, so the value is in the assertions and diagnostics it locks down.

## Important APIs/Data Structures
The primary subject is `std::span` from `<span>` or closely related standard headers. Key APIs exercised are `front` access. Supporting standard headers include `span`.

## Control Flow
The file relies on top-level declarations and compile-time checks without a meaningful runtime control path. Observable container state is checked by reading adapter accessors and then consuming elements to verify ordering semantics.

## Dependencies
Standard-library dependencies are `<span>`. Build orchestration is controlled by DejaGnu directives: `dg-do run { target c++20 xfail *-*-* }`, and `dg-add-options no_pch`.

## Integration Points
This file integrates with the libstdc++ testsuite harness for `span` and validates observable behavior through either `VERIFY`, `static_assert`, or expected diagnostics. The harness marks the case as expected-failure, so it participates mainly as a guardrail for known diagnostic behavior.

## Risks
The main regression risk is that a future libstdc++ change could preserve the surface API of `span` while subtly changing constructor selection, ordering, iterator safety, or exception behavior. Negative tests are especially sensitive to wording, debug-mode configuration, and whether failures happen at compile time, runtime abort, or warning emission.

## Test/Build Signals
DejaGnu treats this as a run-time case in c++20. The file contains 0 `VERIFY` checks, 0 `static_assert` checks, 0 expected warning markers, and 0 expected error markers. Debug mode required: no. Expected failure: yes.
