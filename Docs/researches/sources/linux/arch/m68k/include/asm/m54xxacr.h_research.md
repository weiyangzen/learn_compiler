# Research: sources/linux/arch/m68k/include/asm/m54xxacr.h

## Purpose
Defines cache and ACR policy bits for ColdFire version 4 cores, including cache sizing and default MMU/non-MMU region policies.

## Important APIs/Data Structures
- Publishes CACR and ACR flags for separate instruction/data caches, branch cache, store buffer, cache modes, invalidation, and protection.
- Exposes derived constants such as `ICACHE_SIZE`, `DCACHE_SIZE`, `CACHE_LINE_SIZE`, `CACHE_MODE`, `CACHE_INIT`, `ACR0_MODE`, and `ACR1_MODE`.

## Control Flow
- Compile-time selection adjusts cache sizes for `CONFIG_M5407`, `CONFIG_M54xx`, or `CONFIG_M5441x`.
- Separate macro paths exist for MMU versus non-MMU configurations and for copyback versus writethrough cache policy.

## Dependencies
- Depends on config symbols including `CONFIG_MMU`, `CONFIG_CACHE_COPYBACK`, `CONFIG_RAMBASE`, and `CONFIG_RAMSIZE`.

## Integration Points
- Included by `m5407sim.h`, `m54xxsim.h`, and `m5441xsim.h`, then consumed by early cache/MMU setup.
- `IOMEMBASE` from the SIM headers feeds the MMU ACR policy path.

## Risks
- Incorrect region policy can cache MMIO or fail to cache RAM, causing severe performance or correctness problems.
- The macro set is dense and architecture-specific, so maintenance requires good knowledge of ColdFire v4 cache semantics.

## Test/Build Signals
- Build signal is correct preprocessing across MMU and non-MMU combinations.
- Runtime validation should confirm stable boot, correct cache invalidation, and proper non-cacheable treatment of internal register space.
