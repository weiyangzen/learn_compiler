# Research: sources/linux/arch/arm/mm/cache-xsc3l2.c
## Purpose
This file implements XScale3 outer L2 cache support, including full-cache set/way invalidation and range-based maintenance using temporary virtual mappings for physical addresses.

## Important APIs/Data Structures
- Detection/init: `xsc3_l2_present`, `xsc3_l2_init`.
- Maintenance helpers: `xsc3_l2_inv_range`, `xsc3_l2_clean_range`, `xsc3_l2_flush_range`, `xsc3_l2_inv_all`, `xsc3_l2_flush_all`.
- Mapping helpers: `l2_map_va`, `l2_unmap_va`.

## Control Flow
Initialization runs at `core_initcall` time, confirms the CPU is XSC3 and that an L2 cache is present, checks the L2 enable bit in `CR`, invalidates all ways, and installs `outer_cache` callbacks. Range operations map physical addresses to temporary VAs on highmem systems, handle partial lines with clean+invalidate, iterate over aligned full lines, and unmap on completion. Full invalidate/flush operations derive the set count from the L2 type register and iterate all set/way combinations.

## Dependencies
It depends on highmem helpers, CP15 access, CPU-type detection (`cpu_is_xsc3()`), and the global `outer_cache` interface. It assumes XScale3-specific L2 control register encodings and a 32-byte line size.

## Integration Points
`Makefile` builds it for `CONFIG_CACHE_XSC3L2`, and `Kconfig` exposes that only for `CPU_XSC3`. It integrates by registering outer-cache callbacks during early init if the hardware indicates L2 is present and enabled.

## Risks
Temporary VA mapping is correctness-critical on highmem systems because maintenance instructions operate by virtual address. The driver also assumes the hardware is already enabled by firmware/boot setup; if `CR_L2` is clear, no callbacks are installed, so platform initialization order matters.

## Test/Build Signals
Build signal is `CONFIG_CACHE_XSC3L2`. Runtime signals are the `XScale3 L2 cache enabled` log and correct DMA/cache coherency on XSC3 systems. There are no self-tests beyond successful initialization.
