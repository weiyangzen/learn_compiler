# Research: sources/linux/arch/arm/mm/proc-arm946.S

## Purpose
Supplies noMMU/MPU support for ARM946E-S, with configurable D-cache sizing and protection-region setup for RAM and flash.

## Important APIs/Data Structures
- `CACHE_DSIZE`, `CACHE_DENTRIES`, and related constants parameterize the synthesized cache shape.
- Real work lives in cache helpers, `cpu_arm946_proc_fin`, `cpu_arm946_reset`, and `__arm946_setup`; `switch_mm` remains a stub.
- `define_processor_functions arm946, dabort=nommu_early_abort, pabort=legacy_pabort, nommu=1`.
- `__arm946_proc_info` registers the core.

## Control Flow
- `__arm946_setup()` invalidates caches, disables unused memory regions, programs default/RAM/flash regions, assigns data and instruction access permissions, and returns a control word enabling MPU and caches.
- Cache maintenance either flushes the whole cache or walks by configured segment/entry counts.
- Runtime MMU-style operations are absent; the protection unit is static once set up.

## Dependencies
- Shared macros such as `pr_val` and compile-time platform constants like `CONFIG_DRAM_*` and `CONFIG_FLASH_*`.
- The configurable `CONFIG_CPU_DCACHE_SIZE` build option directly changes the generated cache-loop geometry.

## Integration Points
- Occupies the noMMU processor-function table path and supplies only the cache-function model externally.
- Distinguishes RAM and flash permissions explicitly, so execution/read-write policy is encoded here instead of in page tables.

## Risks
- Misstating the synthesized cache size would make the maintenance loops wrong.
- MPU permissions are encoded manually for each region, so permission bugs would appear as hard faults rather than soft MMU mistakes.

## Test/Build Signals
- Build depends on `CONFIG_CPU_DCACHE_SIZE` and noMMU ARM946 configuration.
- Runtime validation is correct boot, working protection for RAM/flash, and coherent cache behavior.
