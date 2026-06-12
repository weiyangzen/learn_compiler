# Research: sources/llvm-project/libcxx/test/support/double_move_tracker.h

## Purpose
Provides a tiny type that asserts if the same object is moved from more than once, helping tests detect accidental double moves.

## Important APIs/data structures
`support::double_move_tracker` stores a private `moved_from_` flag. It has default and copy construction/assignment, plus move construction and move assignment that inspect and update the flag.

## Control flow
Move construction asserts that the source has not already been moved from, sets the source flag, and initializes the new object as not moved-from. Move assignment performs the same source assertion, marks the source moved-from, and resets the destination flag.

## Dependencies
Uses `<cassert>` and `test_macros.h`.

## Integration points
Used by tests for utilities, containers, algorithms, and range adaptors that must not move from a value more than once.

## Risks
The type detects only moves performed through its special members. It does not model a fully realistic moved-from object beyond the assertion flag.

## Test/build signals
Runtime assertion failure is the core signal. Constexpr-capable move operations allow some misuse to be caught in constant-evaluation tests when assertions are active in the test environment.
