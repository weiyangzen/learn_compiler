# Research: sources/linux/tools/include/asm-generic/bitops/atomic.h

## Purpose

`atomic.h` aliases generic atomic bit operations for tools code.

## Important APIs and Data Structures

- `set_bit` is defined as `test_and_set_bit`.
- `clear_bit` is defined as `test_and_clear_bit`.

## Control Flow

There is no runtime code in this header; callers of `set_bit()` and `clear_bit()` are redirected to the test-and-return variants supplied by the atomic backend.

## Dependencies

It depends on tools asm types, bits-per-long definitions, and prior availability of `test_and_set_bit()` and `test_and_clear_bit()` from the selected atomic implementation.

## Integration Points

The header is included by the generic bitops aggregate so tools users get kernel-style `set_bit`/`clear_bit` names.

## Risks

Aliasing to test variants computes and returns an old-bit value even when callers ignore it, which may be more work than an optimized architecture-specific void operation. Correctness depends on the underlying test-and operations being atomic.

## Test and Build Signals

Compile success confirms the aliases resolve. Runtime checks should verify that `set_bit` sets the target bit and `clear_bit` clears it with atomic behavior inherited from the backend.
