# Research: sources/linux/arch/arm/mm/proc-arm922.S

## Purpose
Implements MMU/cache support for ARM922T, a close relative of ARM920T with different cache geometry and optional writethrough behavior.

## Important APIs/Data Structures
- `cpu_arm922_*` hooks for init, fini, reset, idle, switch, and PTE updates.
- Whole-cache and range-based maintenance routines built around the ARM922 cache constants.
- `arm922_crval` and `__arm922_proc_info`.
- `define_processor_functions arm922, dabort=v4t_early_abort, pabort=legacy_pabort`.

## Control Flow
- `__arm922_setup()` invalidates caches/TLBs and applies the control-register template.
- Whole-cache flushes iterate over segment and entry indices unless writethrough mode allows simpler invalidation.
- Context switching flushes maintenance state, loads the TTBR, and invalidates TLBs.
- PTE updates use `armv3_set_pte_ext` followed by cache clean and write-buffer drain.

## Dependencies
- Shared macros and v4/v5 helper tables such as `v4wbi_tlb_fns`, `v4wb_user_fns`, and either `arm922_cache_fns` or `v4wt_cache_fns`.

## Integration Points
- Bound into CPU detection through the ARM922T ID/mask pair.
- Operates with the legacy abort-handler configuration used by neighboring ARM9 cores.

## Risks
- Cache-flush behavior differs materially between writethrough and writeback builds, so configuration mistakes can show up as coherency bugs.
- The file is tuned to the ARM922 cache shape; overbroad reuse would be unsafe.

## Test/Build Signals
- Build-time differences depend on `CONFIG_CPU_DCACHE_WRITETHROUGH`.
- Runtime signals are correct CPU identification and coherent cache/TLB behavior under context switches and DMA.
