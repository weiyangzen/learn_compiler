# Research: sources/linux/arch/arm/mm/proc-arm925.S

## Purpose
Provides ARM925T and ARM915T support, including TI-specific cache-mode setup details and a special soft-reset path used by OMAP-era hardware.

## Important APIs/Data Structures
- `cpu_arm925_*` runtime hooks.
- `__arm925_setup()` with transparent-mode and writethrough configuration logic.
- `arm925_proc_info` macro emits both ARM925 and ARM915 descriptors.
- `define_processor_functions arm925, dabort=v4t_early_abort, pabort=legacy_pabort`.

## Control Flow
- `cpu_arm925_reset()` first triggers a software reset through a hard-coded control block, then falls through to the generic cache/TLB shutdown sequence.
- `__arm925_setup()` enables TI transparent mode, invalidates caches/TLBs, optionally disables writeback explicitly, and applies `arm925_crval`.
- Runtime context switching and PTE updates use the usual ARM9 flow with explicit write-buffer drains.

## Dependencies
- Shared assembler macros and old v4/v5 helper tables.
- Platform configuration symbols such as `CONFIG_CPU_DCACHE_WRITETHROUGH`, plus the TI-specific CP15 configuration register semantics documented in the comments.

## Integration Points
- CPU matching covers both ARM925T and ARM915T via two `proc_info` records pointing at the same implementation.
- Serves old OMAP-style ARM9 systems that relied on the documented transparent-mode cache behavior.

## Risks
- The comments explicitly call out flaky writeback behavior with DMA-capable peripherals; incorrect cache-mode configuration is a real functional risk.
- The reset path uses fixed physical addresses, making it platform-sensitive despite living in a CPU support file.

## Test/Build Signals
- Build changes materially under `CONFIG_CPU_DCACHE_WRITETHROUGH`.
- Runtime signals include correct boot on ARM925/915 systems, stable DMA, and working software reset behavior.
