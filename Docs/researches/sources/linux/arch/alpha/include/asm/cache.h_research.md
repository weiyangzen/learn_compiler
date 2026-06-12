# Research: sources/linux/arch/alpha/include/asm/cache.h

## Purpose
This header defines Alpha cache-line sizing constants used by alignment-sensitive kernel code.

## Important APIs/data structures
- `L1_CACHE_BYTES` and `L1_CACHE_SHIFT`: 64 bytes for generic/EV6 configurations, otherwise 32 bytes for EV4/EV5-era processors.
- `SMP_CACHE_BYTES`: aliases the L1 line size for shared-cacheline padding decisions.

## Control flow
Compile-time configuration chooses the cache geometry constants based on processor family options.

## Dependencies
- Kconfig symbols `CONFIG_ALPHA_GENERIC` and `CONFIG_ALPHA_EV6`.

## Integration points
- Used by generic kernel alignment, slab, and per-CPU padding logic when building for Alpha.

## Risks
- Incorrect cache-line sizing would cause false-sharing issues or wasted padding.
- The coarse configuration split hides platform nuance but matches the intended processor-family grouping.

## Test/build signals
- Validation is indirect through architecture builds and runtime performance/cacheline-sensitive correctness.
