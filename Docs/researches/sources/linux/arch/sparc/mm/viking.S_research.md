# Research: sources/linux/arch/sparc/mm/viking.S

## Purpose
Implements Viking-family cache and TLB maintenance, including MXCC-aware page flushing and Sun4d SMP-serialized TLB invalidation paths.

## Important APIs/Data Structures
- Exported routines include `viking_flush_page()`, `viking_mxcc_flush_page()`, `viking_flush_cache_*()`, `viking_flush_tlb_*()`, and the SMP variants `sun4dsmp_flush_tlb_*()`.
- Uses the global `sun4dsmp_flush_tlb_spin` lock word when built with SMP.

## Control Flow
- The page-flush routines walk cache tags or MXCC streams to evict one page.
- Cache and TLB paths either flush globally or install a target context and invalidate page or range mappings.
- SMP TLB routines serialize access with `ldstub` spin locking so Sun4d systems do not overlap MMU manipulations.

## Dependencies
- Depends on Viking and MXCC register definitions, SRMMU offsets, and optional SMP build configuration.
- Selected by `srmmu.c` through the Viking operation tables.

## Integration Points
- Supplies the concrete maintenance callbacks used when SRMMU probing identifies Viking-class hardware, including the specialized Sun4d SMP TLB behavior.

## Risks
- The cache-tag walking logic is hardware-specific and easy to break with offset or alignment mistakes.
- The SMP spin-lock section must remain trap-safe and starvation-free because it gates global TLB state changes.

## Test/Build Signals
- Build signals include successful assembly under both UP and SMP configurations.
- Runtime signals are correct cache invalidation on Viking or MXCC systems and stable remote TLB behavior on Sun4d SMP machines.
