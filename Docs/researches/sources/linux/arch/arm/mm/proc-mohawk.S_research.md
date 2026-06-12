# Research: sources/linux/arch/arm/mm/proc-mohawk.S

## Purpose
Implements MMU/cache support for Marvell's Mohawk/PJ1 core, a hybrid design with L2-cached page tables and expanded suspend state.

## Important APIs/Data Structures
- `cpu_mohawk_*` hooks for cache/MMU operations and suspend/resume.
- `cpu_mohawk_suspend_size`, `cpu_mohawk_do_suspend`, `cpu_mohawk_do_resume`.
- `mohawk_crval` and `__88sv331x_proc_info`.
- `define_processor_functions mohawk, dabort=v5t_early_abort, pabort=legacy_pabort`.

## Control Flow
- Cache and DMA helpers follow an ARM926-style model but with Mohawk-specific whole-cache and TTBR behavior.
- `cpu_mohawk_switch_mm()` flushes caches, invalidates I-cache and TLBs, sets page-table caching bits in the TTBR, and loads the new translation base.
- Suspend saves CP14 clock configuration, CP access state, PID, domain, auxiliary control, and control registers; resume restores them, re-enables cached page tables, and jumps through `cpu_resume_mmu`.
- `__mohawk_setup()` invalidates caches/TLBs, preloads the page table into L2, disables coprocessor access by default, and applies `mohawk_crval`.

## Dependencies
- Shared macros and v4/v5 helper tables, especially `v4wbi_tlb_fns` and `v4wb_user_fns`.
- CP14 clock/turbo-mode registers unique to this core family.

## Integration Points
- Selected by the `0x56158000` CPU ID mask in the `proc_info` table.
- The L2 page-table caching bit in TTBR is a core-specific integration point that must match broader page-table expectations.

## Risks
- Suspend/resume has a larger custom register set than most ARM9 files; omissions would only show up under power transitions.
- Forcing page tables into L2 changes coherency assumptions and makes cache maintenance more delicate.

## Test/Build Signals
- `CONFIG_ARM_CPU_SUSPEND` changes the generated function table and code paths.
- Runtime signals are stable context switching, correct CPU detection, and successful suspend/resume on Mohawk hardware.
