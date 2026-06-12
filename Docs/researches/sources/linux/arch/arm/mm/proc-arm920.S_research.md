# Research: sources/linux/arch/arm/mm/proc-arm920.S

## Purpose
Defines ARM920T MMU/cache support, including full cache maintenance routines, context-switch logic, and suspend/resume handling.

## Important APIs/Data Structures
- `cpu_arm920_*` runtime hooks and the `arm920_processor_functions` table.
- Whole-cache, range, coherency, DMA, and PTE-maintenance routines sized for the ARM920 cache geometry.
- Suspend interface `cpu_arm920_suspend_size`, `cpu_arm920_do_suspend`, `cpu_arm920_do_resume`.
- `arm920_crval` and `__arm920_proc_info`.

## Control Flow
- `__arm920_setup()` invalidates caches/TLBs and constructs the initial control word from `arm920_crval`.
- `cpu_arm920_switch_mm()` flushes state, loads the new translation table base, and invalidates TLBs.
- PTE installation uses `armv3_set_pte_ext`, then cleans the PTE cacheline.
- Suspend stores PID, domain, and control register state; resume invalidates caches/TLBs, restores state, reloads TTB, and enters `cpu_resume_mmu`.

## Dependencies
- Shared macros from `proc-macros.S`.
- `v4wbi_tlb_fns`, `v4wb_user_fns`, and either `arm920_cache_fns` or `v4wt_cache_fns` depending on writethrough configuration.

## Integration Points
- Selected by CPU ID `0x41009200`.
- Shares the legacy prefetch-abort path and early-abort data-abort path common to this generation.

## Risks
- Cache behavior differs depending on `CONFIG_CPU_DCACHE_WRITETHROUGH`, so a mismatched configuration can produce DMA coherency issues.
- Suspend/resume correctness depends on the exact CP15 state capture set.

## Test/Build Signals
- `CONFIG_ARM_CPU_SUSPEND` changes the generated processor function table.
- Runtime signals include correct CPU detection, coherent DMA, and successful suspend/resume on ARM920T systems.
