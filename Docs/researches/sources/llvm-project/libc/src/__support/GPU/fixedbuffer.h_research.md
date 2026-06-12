# Research: sources/llvm-project/libc/src/__support/GPU/fixedbuffer.h

## Purpose
Defines a lock-free fixed-capacity buffer used to cache pointer-like values on GPU.

## Important APIs/Data Structures
`FixedBuffer<T, CAPACITY>` stores `T slots[CAPACITY]` and provides `push` and `pop` using `cpp::AtomicRef<T>`.

## Control Flow
`push` scans for an empty slot and CASes it from default value to the new value. `pop` scans for a non-empty slot, exchanges it with default value, and returns the popped value if non-default.

## Dependencies
It depends on libc atomic support and `<stdint.h>`.

## Integration Points
The GPU allocator uses `FixedBuffer<Slab *, CACHED_SLABS>` as a small slab cache.

## Risks
The type assumes `T{}` is an empty sentinel and never a valid cached value. It is linear scan and fixed capacity, so contention and capacity exhaustion are expected under load. AtomicRef requires slot alignment suitable for `T`.

## Test/Build Signals
Tests should cover concurrent push/pop, full and empty states, default-value rejection on pop, and pointer-type use in GPU builds.
