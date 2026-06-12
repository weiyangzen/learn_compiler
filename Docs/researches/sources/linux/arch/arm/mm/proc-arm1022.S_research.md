# Research: sources/linux/arch/arm/mm/proc-arm1022.S

## Purpose
Implements low-level MMU and cache support for the ARM1022E core, again in the same family as ARM1020E but with its own CPU ID table entry.

## Important APIs/Data Structures
- `cpu_arm1022_*` runtime hooks for init, fini, reset, idle, switch, and PTE updates.
- Cache, coherency, and DMA maintenance helpers using the ARM1022 constants.
- `arm1022_crval` and `__arm1022_proc_info`.
- `define_processor_functions arm1022, dabort=v4t_early_abort, pabort=legacy_pabort`.

## Control Flow
- Boot setup enters `__arm1022_setup()`, invalidates caches/TLBs, applies the control-register template, and returns to the generic head code.
- Runtime MM operations follow the legacy sequence of cache maintenance, TTBR load, and TLB invalidation.
- PTE writes use `armv3_set_pte_ext` plus an explicit D-cache line clean.

## Dependencies
- Shared assembly macros and old-style ARM page-table helper tables.
- Generic abort handlers and v4/v5 cache/TLB helper vectors.

## Integration Points
- Integrated through the `__arm1022_proc_info` match table for CPU ID `0x4105a220`.
- Exposes EDSP capability and the `arm1022_processor_functions` table to the generic ARM processor layer.

## Risks
- Like neighboring files, this path is fragile to incorrect cache-geometry assumptions and depends on legacy abort/MMU conventions.
- It inherits the broad maintenance strategy of flushing heavily around context switches, which is safe but performance-sensitive.

## Test/Build Signals
- Build verification is largely symbol and `proc_info` correctness.
- Runtime verification is correct CPU match and successful user/kernel address-space switches on ARM1022E hardware.
