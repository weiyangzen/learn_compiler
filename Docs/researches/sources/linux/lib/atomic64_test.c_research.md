# Research: sources/linux/lib/atomic64_test.c

## Purpose
`atomic64_test.c` is a loadable self-test module for the kernel atomic and atomic64 APIs. It verifies operation results and return values for the common atomic operation families.

## Important APIs and Data Structures
- Test entry/exit: `test_atomics_init()` and `test_atomics_exit()` via `module_init()` and `module_exit()`.
- Main test bodies: `test_atomic()` for `atomic_t` and `test_atomic64()` for `atomic64_t`.
- Macro test harnesses: `TEST`, `FAMILY_TEST`, `TEST_RETURN`, `TEST_FETCH`, `TEST_ARGS`, `XCHG_FAMILY_TEST`, `CMPXCHG_FAMILY_TEST`, `INC_RETURN_FAMILY_TEST`, and `DEC_RETURN_FAMILY_TEST`.

## Control Flow
Module initialization runs the 32-bit atomic tests and then the 64-bit atomic tests. Each test resets an atomic variable, executes one operation, computes the expected result in a scalar, and asserts the observed value and return value with `WARN()` or `BUG_ON()`.

## Dependencies
The module depends on `linux/atomic.h`, module initialization support, and `linux/bug.h`. On x86 it includes CPU feature information to print whether CX8 and SSE are available.

## Integration Points
This file validates the public atomic API, including whichever arch-specific or generic implementation is selected. It is especially relevant for `atomic64.c` because the generic implementation is intended to be API-compatible with native operations.

## Risks
- The test is deterministic and single-threaded; it does not stress contention or ordering.
- It deliberately uses `BUG_ON()` for many failures, so a bad implementation can crash the test kernel.
- It directly checks `v.counter` in several places, which is acceptable for this internal test but not a normal API pattern.

## Test/Build Signals
- Build as a module or built-in with the relevant atomic test configuration.
- Successful load prints `passed` or an x86-specific platform feature message.
- Any mismatch triggers warnings or BUG failures during module initialization.
