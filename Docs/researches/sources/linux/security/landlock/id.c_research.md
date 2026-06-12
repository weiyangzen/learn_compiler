# Research: sources/linux/security/landlock/id.c

## Purpose
Generates unique, partially randomized 64-bit IDs for Landlock audit-visible objects such as domains.

## Important APIs and Data Structures
- Global `next_id` is an `atomic64_t` initialized once from boot randomness.
- `landlock_init_id()` initializes the counter above 32-bit range with a random low component.
- `landlock_get_id_range()` returns the first ID in a reserved range and advances by the requested count plus four random bits.
- Private `get_id_range()` contains testable range-allocation logic.

## Control Flow
During setup, `landlock_init_id()` seeds `next_id`. Callers request one or more IDs; the atomic fetch-add returns a stable base and advances by `number_of_ids + random_4bits`. The random step makes exact next-ID guessing less precise while preserving monotonic ordering.

## Dependencies
Compiled with `CONFIG_AUDIT`. Depends on atomic operations, random helpers, and KUnit for tests.

## Integration Points
`domain.c` calls `landlock_get_id_range(1)` when initializing hierarchy audit state. `setup.c` calls initialization after hooks are registered.

## Risks
Calling `landlock_get_id_range()` before initialization triggers a warning and returns the pre-init value. Overflow is theoretically possible only after an impractically large number of allocations, but consumers should treat IDs as opaque.

## Test/Build Signals
KUnit tests cover initialization bounds, one-time initialization, and range advancement for several random step values. Runtime signal is nonzero domain IDs greater than `U32_MAX`.
