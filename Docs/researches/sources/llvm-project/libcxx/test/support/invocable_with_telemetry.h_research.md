# Research: sources/llvm-project/libcxx/test/support/invocable_with_telemetry.h

## Purpose
Wraps a callable and records invocation, move, and copy counts so C++20 tests can observe how algorithms or wrappers store and call function objects.

## Important APIs/data structures
`invocable_telemetry` holds `invocations`, `moves`, and `copies`. `invocable_with_telemetry<F>` stores an `F` and a pointer to telemetry. It conditionally provides move and copy constructors/assignments based on `F` concepts and forwards calls through `std::invoke`.

## Control flow
Construction stores the callable and telemetry address. Copy and move operations assert that the source telemetry is valid, transfer or copy the callable, and increment telemetry counters. Move operations null out the source telemetry pointer. `operator()` asserts a valid telemetry pointer, increments invocations, and invokes the stored callable with forwarded arguments.

## Dependencies
Requires C++20. Uses `<cassert>`, `<concepts>`, `<functional>`, and `<utility>`.

## Integration points
Used by ranges and callable-wrapper tests that need to distinguish copies, moves, and actual invocations of a function object.

## Risks
Moved-from wrappers cannot be invoked because their telemetry pointer is nulled. Self-assignment asserts. The deduction guide declaration mentions separate int counters but the class constructor accepts `invocable_telemetry&`, so callers should use the primary constructor shape.

## Test/build signals
Pre-C++20 builds error intentionally. Runtime counter values validate object movement and invocation counts; assertions catch invalid moved-from use.
