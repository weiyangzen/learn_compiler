# Research: sources/linux/arch/arm/mm/proc-feroceon.S

## Purpose
Provides Marvell Feroceon MMU/cache support, including dynamic cache-geometry discovery, optional L2 maintenance, range-based DMA/cache operations on newer revisions, and suspend/resume support.

## Important APIs/Data Structures
- `__cache_params_loc`: writable storage populated at init with set/way loop bounds.
- Standard `cpu_feroceon_*` hooks plus many cache/DMA helpers, including range-based variants.
- Suspend hooks `cpu_feroceon_suspend_size`, `cpu_feroceon_do_suspend`, and `cpu_feroceon_do_resume`.
- `feroceon_proc_info` macro emits descriptors for several Feroceon revisions with either `feroceon_cache_fns` or `feroceon_range_cache_fns`.

## Control Flow
- `cpu_feroceon_proc_init()` reads the cache type register, derives the set/way loop parameters, stores them in `__cache_params_loc`, and optionally disables quirky VFP behavior.
- Cache flushing can iterate by discovered set/way geometry, while newer revisions can use CP15 range operations for page and DMA maintenance.
- `cpu_feroceon_switch_mm()` flushes caches, preserves the return address in `r2`, reloads the TTBR, invalidates the TLB, and returns through the saved register.
- Suspend/resume saves PID, domain, and control state, then restores them through `cpu_resume_mmu`.

## Dependencies
- Shared macros from `proc-macros.S`, optional Feroceon L2 support config, and optional VFP state knobs.
- Legacy v4/v5 helper tables plus Feroceon-specific user/cache function tables.

## Integration Points
- CPU detection covers old-ID and multiple 88FR variants; the selected `cache` function table changes by revision.
- Exposes range-based DMA and cache maintenance that wider arch code can select through the processor function tables.

## Risks
- Dynamic cache-geometry derivation must match the hardware register encoding exactly; errors would break every set/way maintenance loop.
- L2 handling is configuration-sensitive and easy to underflush or overflush if mismatched to hardware.
- The `switch_mm` return-address preservation trick is subtle and register-contract dependent.

## Test/Build Signals
- Build varies with `CONFIG_CACHE_FEROCEON_L2`, `CONFIG_CACHE_FEROCEON_L2_WRITETHROUGH`, `CONFIG_VFP`, and `CONFIG_ARM_CPU_SUSPEND`.
- Runtime validation includes correct CPU/revision matching, DMA coherency, and stable suspend/resume on supported Feroceon parts.
