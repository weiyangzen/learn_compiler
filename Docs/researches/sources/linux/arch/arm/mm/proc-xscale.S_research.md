# Research: sources/linux/arch/arm/mm/proc-xscale.S

## Purpose
This file is the XScale processor backend for ARM Linux, implementing reset, idle, cache maintenance, DMA cache operations, MMU switching, PTE programming, suspend/resume, and CPU identification for multiple XScale variants.

## Important APIs/Data Structures
- Exports `cpu_xscale_*` processor hooks, cache helpers like `xscale_flush_kern_cache_all`, DMA helpers such as `xscale_dma_map_area`, and suspend routines when enabled.
- Helper macros `cpwait`, `cpwait_ret`, and `clean_d_cache` encode XScale synchronization and full D-cache cleaning behavior, including the alternating `CLEAN_ADDR` trick.
- `cpu_xscale_mt_table` maps Linux memory types to XScale PTE encoding, and `cpu_xscale_set_pte_ext` contains erratum-aware PTE programming.
- `xscale_crval` stores the clear/set masks for control-register initialization.
- The `xscale_proc_info` macro emits `proc_info` objects for many concrete XScale MIDR matches.

## Control Flow
- Cache and DMA helpers choose line-by-line or full-cache paths, optionally invalidating I-cache/BTB when executable mappings are involved.
- `cpu_xscale_switch_mm` cleans the D-cache, flushes instruction-side state, writes TTBR, invalidates TLBs, and waits for CP15 completion.
- `cpu_xscale_set_pte_ext` executes a shared prologue, applies erratum 40 by forcing write-through on user read-only writeback mappings, looks up memory-type bits, and commits the PTE.
- Suspend logic snapshots selected CP14/CP15 registers into a buffer; resume restores them, reinstalls TTBR, and branches to `cpu_resume_mmu` with the saved control register.
- `__xscale_setup` performs early invalidations, grants CP6 access, loads `xscale_crval`, and returns the updated SCTLR value.

## Dependencies
- Depends on `proc-macros.S`, ARM MMU/cache headers, and XScale-specific page-table macros.
- Controlled by `CONFIG_ARM_CPU_SUSPEND` and by CPU-selection config symbols that decide whether the resulting `proc_info` records are used.
- Integrates with `v4wbi_tlb_fns`, `xscale_mc_user_fns`, and cache function tables defined in peer files.

## Integration Points
- Symbols are referenced from [`sources/linux/arch/arm/mm/proc.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/mm/proc.c).
- `proc_info` records bind specific MIDRs like PXA and IXP families to `xscale_processor_functions` and associated TLB/cache tables.
- DMA and cache helpers influence generic DMA API correctness and self-modifying/executable mapping behavior.

## Risks
- The alternating clean-address trick is subtle and specific to XScale eviction behavior; changing it casually risks non-obvious cache corruption.
- The file contains errata workarounds that are easy to delete or bypass accidentally when refactoring around PTE or DMA paths.
- Because multiple SoC families share this backend, one change can have broad cross-platform impact.

## Test/Build Signals
- Successful assembly and correct registration of all `proc_info` variants are the main build signals.
- Runtime signals are stable boot, correct DMA/cache behavior, working suspend/resume, and correct page attributes on XScale hardware.
- There are no localized tests; failures surface as coherency bugs, stale code execution, or boot-time MMU faults.

