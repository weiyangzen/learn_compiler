# Research: sources/linux/include/asm-generic/bitops/ext2-atomic.h

## Purpose
Provides generic ext2 atomic bitmap operations using an explicit lock around little-endian non-atomic bit operations.

## Important APIs/Data Structures
Defines `ext2_set_bit_atomic(lock, nr, addr)` and `ext2_clear_bit_atomic(lock, nr, addr)` as statement-expression macros that lock, call `ext2_set_bit` or `ext2_clear_bit`, unlock, and return the old bit value.

## Control Flow
Each macro acquires the supplied lock with `spin_lock`, performs the bitmap update, saves the return value, releases with `spin_unlock`, and returns the saved value.

## Dependencies
Requires spinlock APIs and ext2 little-endian bit helpers from the include context.

## Integration Points
Used by ext2-style filesystem bitmap allocation paths on architectures without native endian-aware atomic bit operations.

## Risks
Correctness depends on all competing bitmap updates using the same lock. Passing the wrong lock or using unlocked helpers concurrently can corrupt allocation bitmaps.

## Test/Build Signals
Filesystem concurrency tests, ext2 allocation/free stress, and lockdep coverage validate the locking contract.
