# Research: sources/llvm-project/libcxx/test/support/MoveOnly.h

## Purpose
Provides move-only test types with comparison, hashing, arithmetic-like helpers, and comma-operator deletion for generic library tests.

## Important APIs/Data Structures
`MoveOnly` deletes copy operations, defines move construction/assignment that transfers `data_` and clears the source, exposes `get()`, comparisons, optional spaceship, `operator+`, `operator*`, and deleted comma operators. `TrivialMoveOnly` has the same public behavior but defaulted move operations. Both specialize `std::hash`.

## Control Flow
Move operations transfer stored integer state. Comparisons and hashing are value-based. Arithmetic helpers return new objects with combined values.

## Dependencies
Depends on `<cstddef>`, `<functional>`, and `test_macros.h`.

## Integration Points
Used across libc++ tests to verify APIs support move-only types and, separately, trivially move-only types.

## Risks
Moved-from `MoveOnly` is intentionally observable as zero; tests should not generalize that to arbitrary move-only types. Deleted comma operators catch accidental comma-expression misuse in generic code.

## Test/Build Signals
Header-only support. Build failures usually indicate an API improperly requires copyability or uses comma expressions.
