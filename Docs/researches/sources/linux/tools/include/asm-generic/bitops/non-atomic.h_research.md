# Research: sources/linux/tools/include/asm-generic/bitops/non-atomic.h

## Purpose
Implements non-atomic bit set, clear, toggle, test-and-modify, and test helpers for memory bitmaps.

## Important APIs/data structures
`___set_bit`, `___clear_bit`, `___change_bit`, `___test_and_set_bit`, `___test_and_clear_bit`, `___test_and_change_bit`, and `_test_bit`.

## Control flow
Each helper computes `BIT_MASK(nr)` and indexes `addr + BIT_WORD(nr)`. Mutating operations read or write the target word directly; test-and operations snapshot the old word before updating and return whether the bit was previously set.

## Dependencies
Includes `linux/bits.h` for `BIT_MASK`, `BIT_WORD`, and `BITS_PER_LONG`; depends on `bool` and inline attributes from the surrounding include stack.

## Integration points
`linux/bitops.h` wraps these names through `bitop()` and exposes the double-underscore bit APIs used by bitmap code.

## Risks
Operations are explicitly non-atomic and may be reordered, so racing callers can lose updates. The volatile parameter does not provide inter-thread synchronization.

## Test/build signals
Unit-level bitmap tests should validate bit positions across word boundaries; concurrency tests should avoid treating these helpers as atomic primitives.
