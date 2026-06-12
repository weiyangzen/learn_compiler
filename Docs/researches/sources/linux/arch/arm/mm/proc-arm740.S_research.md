# Research: sources/linux/arch/arm/mm/proc-arm740.S

## Purpose
Implements noMMU/MPU-style processor support for ARM740T, including protection-area programming for RAM and flash instead of page-table management.

## Important APIs/Data Structures
- Mostly stubbed `cpu_arm740_*` hooks, with real work concentrated in `cpu_arm740_proc_fin`, `cpu_arm740_reset`, and `__arm740_setup`.
- Region setup writes CP15 area registers directly for default, RAM, and flash regions.
- `define_processor_functions arm740, dabort=v4t_late_abort, pabort=legacy_pabort, nommu=1`.
- `__arm740_proc_info` registers the nommu processor description.

## Control Flow
- Boot setup invalidates caches, disables unused protection areas, configures area 0 as a 4 GB default region, and programs RAM and optional flash areas based on `CONFIG_DRAM_*` and `CONFIG_FLASH_*`.
- It then marks regions cacheable/write-bufferable, grants broad access permissions, and returns the control word enabling MPU, cache, and write buffer.
- Runtime `switch_mm` and similar functions are no-ops because there is no page-table context switch in this nommu path.

## Dependencies
- CP15 protection-unit semantics, build-time DRAM/flash configuration symbols, and shared macro helpers.
- No dependency on generic ARM page-table helper tables because the processor descriptor sets those slots to zero.

## Integration Points
- Tied to noMMU ARM boot via `nommu_early_abort`-style expectations in the wider noMMU code.
- Uses `v4_cache_fns` as its cache model, while MMU/user/TLB function tables are absent.

## Risks
- Region sizing is computed manually from configured RAM/flash sizes; invalid platform constants would misprogram the MPU.
- Because this is nommu, many generic MM assumptions do not apply, so accidental reuse from MMU code would fail immediately.

## Test/Build Signals
- Build is only meaningful for noMMU ARM740 configurations.
- Runtime validation is successful early boot with correct RAM/flash accessibility and stable exception handling.
