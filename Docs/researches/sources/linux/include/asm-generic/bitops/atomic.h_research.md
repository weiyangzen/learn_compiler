# Research: sources/linux/include/asm-generic/bitops/atomic.h

## Purpose
Implements generic atomic bit operations using atomic-long fetch/or/andnot/xor primitives.

## Important APIs/Data Structures
Defines `arch_set_bit`, `arch_clear_bit`, `arch_change_bit`, `arch_test_and_set_bit`, `arch_test_and_clear_bit`, and `arch_test_and_change_bit`, then includes instrumented atomic bitop wrappers.

## Control Flow
Each helper advances to the word containing the bit with `BIT_WORD(nr)`, builds a mask with `BIT_MASK(nr)`, performs an atomic operation, and for test-and operations returns whether the bit was previously set.

## Dependencies
Includes Linux atomic and compiler headers plus `asm/barrier.h`. Requires `raw_atomic_long_*`, `atomic_long_t`, `BIT_WORD`, and `BIT_MASK`.

## Integration Points
Used by generic bitmap, flags, locking, filesystem, and scheduler code needing atomic bit modification.

## Risks
Casting volatile unsigned long storage to `atomic_long_t *` assumes compatible layout. Atomic ordering and instrumentation must match Linux atomic bitops documentation.

## Test/Build Signals
Atomic bitop selftests, KCSAN/instrumented builds, and concurrent bitmap/flag stress tests are the key signals.
