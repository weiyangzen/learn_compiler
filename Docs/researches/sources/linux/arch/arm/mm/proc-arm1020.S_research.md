# Research: sources/linux/arch/arm/mm/proc-arm1020.S

## Purpose
Defines the ARM1020T processor support package: cache/TLB maintenance, MMU context switch hooks, reset/idle routines, and the `proc_info` descriptor used during CPU selection.

## Important APIs/Data Structures
- Entry points such as `cpu_arm1020_proc_init`, `cpu_arm1020_proc_fin`, `cpu_arm1020_reset`, `cpu_arm1020_do_idle`, `cpu_arm1020_switch_mm`, and `cpu_arm1020_set_pte_ext`.
- Cache-operation routines including whole-cache, range, coherency, and DMA helpers.
- `arm1020_crval` and `__arm1020_proc_info`: control-register defaults and CPU identification metadata.
- `define_processor_functions arm1020, dabort=v4t_early_abort, pabort=legacy_pabort`.

## Control Flow
- Early CPU selection reaches `__arm1020_setup()`, which invalidates caches/TLBs, applies `arm1020_crval`, and returns the control-register value for the boot path.
- Runtime MM operations use `cpu_arm1020_switch_mm()` to flush caches/TLBs and load the new page-table base.
- PTE installation uses the shared `armv3_set_pte_ext` macro followed by D-cache cleanout.
- Shutdown/restart paths funnel through `cpu_arm1020_proc_fin()` and `cpu_arm1020_reset()`.

## Dependencies
- Shared assembler helpers from `proc-macros.S`.
- ARM v4/v5-era TLB, user, and cache function tables referenced from `__arm1020_proc_info`.
- Generic abort handlers `v4t_early_abort` and `legacy_pabort`.

## Integration Points
- `__arm1020_proc_info` binds this file into the ARM processor-detection table.
- `arm1020_processor_functions` is exported indirectly through core processor selection and consumed by the rest of arch/arm MM code.

## Risks
- All correctness depends on matching the ARM1020 cache geometry constants and CP15 semantics; a wrong variant wired to this file would mismanage caches.
- The file assumes legacy short-descriptor MMU behavior and legacy prefetch-abort reporting.

## Test/Build Signals
- Build signals include successful assembly of the processor table and symbol references to v4/v5 helper tables.
- Runtime validation is CPU detection, stable context switching, and correct DMA/cache behavior on ARM1020T hardware.
