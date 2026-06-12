# Research: sources/linux/kernel/kcsan/selftest.c

## Purpose
`kcsan/selftest.c` provides short boot-time KCSAN selftests for watchpoint encoding, access-range matching, and barrier instrumentation correctness.

## Important APIs/Data Structures
- `ITERS_PER_TEST` controls randomized encode/decode iterations.
- `test_encode_decode()` verifies that encoded watchpoints decode to the expected masked address, size, and write flag.
- `test_matching_access()` checks fixed overlapping and non-overlapping address ranges, including documentation of zero-size behavior.
- `test_barrier()` checks that common barrier and atomic/lock operations clear weak-memory reorder state when required.
- `test_spinlock` is a local lock fixture for barrier checks.

## Control Flow
`postcore_initcall(kcsan_selftest)` runs three tests and counts passes. Encoding tests use random sizes, addresses, and write flags. Matching tests use fixed examples. Barrier tests run only when weak-memory state exists and SMP is enabled; they seed `current->kcsan_ctx.reorder_access`, execute barrier expressions, and verify the reorder access was invalidated. If any test fails, the selftest panics.

## Dependencies
- Internal `encoding.h` helpers and public KCSAN barrier/atomic annotation behavior.
- Random number generation, atomics, bit operations, spinlocks, and kernel memory barriers.
- `CONFIG_KCSAN_WEAK_MEMORY` and `CONFIG_SMP` determine whether barrier checks do work.
- The Makefile enables `KCSAN_INSTRUMENT_BARRIERS_selftest.o`.

## Integration Points
- Runs early via `postcore_initcall`, before the full KUnit suite.
- Validates assumptions relied on by `core.c` and `report.c`.
- Complements `kcsan_test.c`, which performs broader runtime/report tests.

## Risks
- The selftest panics on failure, so it is intentionally strict for enabled configurations.
- Barrier expectations are architecture/compiler-sensitive and depend on KCSAN barrier instrumentation being active for this object.
- It does not exhaustively test all atomic operations; it is a short sanity suite.

## Test/Build Signals
- Successful boot logs `selftest: 3/3 tests passed` when all tests run.
- Any failed check logs a specific warning/error and ends in `panic("selftests failed")`.
- Build inclusion is gated by `CONFIG_KCSAN_SELFTEST`.
