# Research: sources/linux/arch/arm/mm/cache-feroceon-l2.c
## Purpose
This file implements Feroceon outer L2 cache support, including range maintenance, optional writethrough override, and enable-time manipulation of CPU/L2 feature bits.

## Important APIs/Data Structures
- Outer-cache entry points: `feroceon_l2_inv_range`, `feroceon_l2_clean_range`, `feroceon_l2_flush_range`.
- Init/lifecycle helpers: `disable_l2_prefetch`, `enable_l2`, `feroceon_l2_init`, `feroceon_of_init`.
- Address helpers: `l2_get_va`, `l2_put_va`, `calc_range_end`.
- Global mode flag: `l2_wt_override`.

## Control Flow
Range maintenance rounds boundaries, handles partial lines with clean+invalidate, and then iterates in page-bounded chunks because the controller’s range ops require virtual-address translations that must stay within a page. Initialization disables L2 prefetch if needed, registers the outer-cache callbacks, and enables L2 only after temporarily disabling L1 D-cache and I-cache, invalidating the L2, and toggling the feature bit in the CPU extra-features register. DT init optionally adjusts Kirkwood writethrough policy before running the generic init.

## Dependencies
It depends on highmem mapping for temporary VA creation, CP15 access helpers, `outer_cache` function-pointer infrastructure from `<asm/cacheflush.h>`, and DT helpers for discovering Marvell compatibles. Hardware constants come from `<asm/hardware/cache-feroceon-l2.h>`.

## Integration Points
`Makefile` builds it under `CONFIG_CACHE_FEROCEON_L2`. It installs callbacks into the global `outer_cache` structure and exposes `feroceon_of_init()` for DT-based platform bring-up.

## Risks
The controller’s range operations stall the CPU and cannot cross page boundaries, so the chunking logic is correctness-critical. Enabling/disabling L2 requires synchronized manipulation of L1 state; if firmware leaves L2 on unexpectedly, the file only logs a firmware bug, indicating bootloader cooperation matters.

## Test/Build Signals
Build signal is `CONFIG_CACHE_FEROCEON_L2`. Runtime signals include init logs about prefetch disable, L2 enable, and writethrough mode. Cache/DMA correctness on Marvell Feroceon systems is the real validation path; there are no dedicated self-tests.
