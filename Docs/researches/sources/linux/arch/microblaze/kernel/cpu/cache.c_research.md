# Research: sources/linux/arch/microblaze/kernel/cpu/cache.c

## Purpose
Implements MicroBlaze instruction and data cache management, then selects a runtime cache-operations table (`mbc`) matching CPU features and cache policy.

## Important APIs/Data Structures
The file provides low-level helpers that toggle cache enable bits through either `msrset/msrclr` or explicit MSR read/modify/write sequences. The central data structure is `struct scache *mbc`, populated from static variants such as `wb_msr`, `wb_nomsr`, `wt_msr`, and `wt_nomsr_noirq`. Core exported behaviors are reached through `microblaze_cache_init()` and the callbacks referenced by generic cacheflush code.

## Control Flow
Range and whole-cache helpers normalize addresses with `CACHE_LOOP_LIMITS`, then emit `wic`, `wdc`, `wdc.flush`, or `wdc.clear` loops. Some paths disable interrupts and/or temporarily disable caches, depending on CPU generation and whether MSR instructions exist. `microblaze_cache_init()` inspects `cpuinfo.use_instr`, `cpuinfo.dcache_wb`, and `cpuinfo.ver_code`, selects the matching `struct scache`, warns on known write-back issues for older cores, then enables D-cache and invalidates/enables I-cache.

## Dependencies
Uses `asm/cacheflush.h`, `linux/cache.h`, `asm/cpuinfo.h`, and `asm/pvr.h`. Runtime behavior is driven by the global `cpuinfo` structure filled earlier in boot.

## Integration Points
This is the architecture cache backend used by DMA sync, ftrace code patching, signal trampoline patching, module finalization, and general cache flush/invalidate paths across the MicroBlaze port.

## Risks
The file contains explicit hardware-version quirks: older write-back cores are flagged as problematic, and comments note noMMU boot issues if invalidation is done blindly. A bad `cpuinfo` description would select the wrong cache model and break coherency.

## Test/Build Signals
Build signal is inclusion in `kernel/cpu/Makefile` and tracing exclusion there. Runtime signals are the `pr_info()` variant banners such as `wb_msr` and the warning about write-back not working properly on older versions.
