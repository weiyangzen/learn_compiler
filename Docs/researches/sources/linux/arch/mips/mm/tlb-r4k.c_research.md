# Research: sources/linux/arch/mips/mm/tlb-r4k.c

## Purpose
Provides TLB maintenance, configuration, and PM integration for R4000-style MIPS MMUs, including FTLB/VTLB variants, micro-TLB flushes, hugepage awareness, and resume-time reconfiguration.

## Important APIs/data structures
- Flush/update APIs: `local_flush_tlb_all()`, `local_flush_tlb_range()`, `local_flush_tlb_kernel_range()`, `local_flush_tlb_page()`, `local_flush_tlb_one()`, `__update_tlb()`.
- Top-level setup: `tlb_init()`, `r4k_tlb_configure()`, and the PM notifier registered by `r4k_tlb_init_pm()`.
- Helpers for Loongson micro-TLBs, transparent hugepage detection, FTLB uniquification, `ntlb=` parsing, and native `EntryHi` access.
- Uses `current_cpu_data` fields for wired, VTLB, and FTLB geometry.

## Control flow
Flush paths stop the hardware table walker, operate on paired even/odd pages, and either invalidate whole TLB structures or probe/write specific entries depending on range size and CPU capabilities. `__update_tlb()` walks the page-table hierarchy to fetch the live PTE, probes the current TLB entry, and writes the updated even/odd pair. Initialization configures TLB sizing, runs uniquification for duplicate VTLB/FTLB entries when required, builds refill handlers, and registers a PM notifier to restore state after low-power transitions.

## Dependencies
Depends on CPU feature flags, TLB hazard helpers, page-table walking macros, hugepage support, sort routines, and `tlbex.c` for generated exception fastpaths.

## Integration points
This is the main MMU backend for many MIPS systems. It interfaces with generic MM, hugepage support, suspend/resume, command-line parsing, and runtime-generated exception handlers.

## Risks
The logic is feature-dense and hardware-specific. FTLB/VTLB coexistence, MMID support, hardware table walkers, and micro-TLB side effects create many configuration-dependent paths where a wrong hazard or geometry assumption can break memory management subtly.

## Test/build signals
Signals include `EXPORT_SYMBOL(local_flush_tlb_all)`, `__setup("ntlb=", ...)`, PM notifier registration, and transparent-hugepage detection. Real coverage comes from boot, fault, suspend/resume, and hugepage workloads on affected CPUs.
