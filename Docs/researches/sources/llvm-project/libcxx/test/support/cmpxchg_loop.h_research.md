# Research: sources/llvm-project/libcxx/test/support/cmpxchg_loop.h

## Purpose
Provides bounded retry wrappers around weak atomic compare-exchange operations so tests can tolerate permitted spurious failures.

## Important APIs/data structures
`cmpxchg_weak_loop(A&, value_type&, value_type)` calls member `compare_exchange_weak`. Its overload accepts explicit success and failure memory orders. `c_cmpxchg_weak_loop(A*, value_type*, value_type)` calls C-style `std::atomic_compare_exchange_weak`; its overload uses `std::atomic_compare_exchange_weak_explicit`.

## Control flow
Each helper loops up to ten attempts. It returns `true` immediately on a successful compare-exchange and `false` after all retries fail. The expected argument is passed through to the underlying operation and may be modified on failure.

## Dependencies
Includes `<atomic>` and relies on the atomic type exposing `value_type`.

## Integration points
Used by atomic tests that must assert compare-exchange semantics without failing because weak operations may spuriously fail.

## Risks
The fixed ten-iteration bound is a test convenience, not a general lock-free algorithm. On a heavily contended atomic, a legitimate repeated failure still returns `false`.

## Test/build signals
Build failures indicate an atomic-like type without the expected API. Runtime test failures distinguish actual compare-exchange failure from transient weak failures by allowing retry slack.
