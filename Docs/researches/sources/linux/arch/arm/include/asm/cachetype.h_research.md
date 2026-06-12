# Research: sources/linux/arch/arm/include/asm/cachetype.h

## Purpose
Encodes ARM cache topology/type flags and provides helpers to query cache aliasing behavior and read cache-identification registers.

## Important APIs/data structures
- Cache-type flags `CACHEID_VIVT`, `CACHEID_VIPT_*`, `CACHEID_ASID_TAGGED`, `CACHEID_PIPT`.
- Query macros `cache_is_vivt()`, `cache_is_vipt_nonaliasing()`, `icache_is_pipt()`, `cpu_dcache_is_aliasing()`.
- Global `cacheid` and helper `cacheid_is()`.
- Cache-selector constants `CSSELR_*` and accessors `set_csselr()`, `read_ccsidr()`, `read_clidr()`.

## Control flow
`cacheid_is()` masks the runtime `cacheid` bits against architecture-minimum and configuration-allowed capabilities, so impossible or disabled cache modes are filtered out. Accessor implementations branch at compile time between CP15-based ARM cores and V7M MMIO-based register access.

## Dependencies
Depends on architecture version macros, cache configuration options, and optionally V7M-specific register definitions for the MMIO implementation.

## Integration points
Used heavily by `cacheflush.h` and other memory-management code to choose the right maintenance strategy for the active cache design.

## Risks
These flags are foundational to cache-flush policy; a wrong `cacheid` interpretation would misclassify aliasing behavior and propagate subtle coherency bugs. The V7M alternative path has a different access mechanism and must stay logically equivalent.

## Test/build signals
Build signal is successful compilation under both CP15 and V7M configurations. Runtime validation is indirect through correct cache-maintenance decisions elsewhere.
