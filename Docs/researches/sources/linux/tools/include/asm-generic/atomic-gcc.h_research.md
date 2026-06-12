# Research: sources/linux/tools/include/asm-generic/atomic-gcc.h

## Purpose

`atomic-gcc.h` provides generic GCC built-in based atomic operations for tools code that needs kernel-like `atomic_t` and bit operations outside the kernel.

## Important APIs and Data Structures

- `ATOMIC_INIT(i)` initializes an `atomic_t` counter.
- `atomic_read()`, `atomic_set()`, `atomic_inc()`, `atomic_dec_and_test()`, and `atomic_cmpxchg()` implement basic atomic access/update.
- `cmpxchg()` maps to `__sync_val_compare_and_swap()`.
- `test_and_set_bit()` and `test_and_clear_bit()` atomically modify bitmaps using `BIT_MASK()` and `BIT_WORD()`.

## Control Flow

All operations are inline. Reads use `READ_ONCE`, increments/decrements use GCC `__sync_*` builtins, compare-exchange returns the prior value, and bit helpers advance to the containing word before applying atomic fetch-or/fetch-and.

## Dependencies

The header depends on tools versions of Linux compiler, type, and bitops headers and on GCC-compatible `__sync` atomic builtins.

## Integration Points

It backs generic tools bitops and atomic users that include the tools Linux headers rather than kernel headers directly.

## Risks

`atomic_set()` is a plain store rather than a `WRITE_ONCE` or exchange. The old `__sync` builtins are conservative but less expressive than newer `__atomic` APIs. Correct bit numbering depends on `BIT_MASK` and `BIT_WORD` definitions from the surrounding bitops headers.

## Test and Build Signals

Compile success confirms `atomic_t`, `READ_ONCE`, and bit macros are available. Runtime/concurrency signals include correct reference counts, successful zero detection from `atomic_dec_and_test()`, and accurate old-bit returns from test-and-set/clear.
