# Research: sources/linux/tools/include/linux/cache.h

## Purpose
Defines cache-line size constants for tools builds.

## Important APIs/data structures
`L1_CACHE_SHIFT`, `L1_CACHE_BYTES`, and `SMP_CACHE_BYTES`.

## Control flow
No runtime flow; constants resolve to a 32-byte line size.

## Dependencies
Standalone guarded header.

## Integration points
Provides minimal cache alignment values for kernel-derived code that expects these macros.

## Risks
The fixed 32-byte value may not match the host CPU cache line, so it is a compatibility default rather than a tuning oracle.

## Test/build signals
Compile-only validation plus any alignment-sensitive tests in consumers.
