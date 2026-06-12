# Research: sources/linux/arch/arm/mm/proc-sa110.S

## Purpose
Provides StrongARM-110 MMU/cache support, including clock-switch control and a context-switch path that relies on the generic v4 writeback cache flush routine.

## Important APIs/Data Structures
- `cpu_sa110_*` hooks for init, fini, reset, idle, D-cache cleaning, switch_mm, and PTE updates.
- `sa110_crval` and `__sa110_proc_info`.
- `define_processor_functions sa110, dabort=v4_early_abort, pabort=legacy_pabort`.

## Control Flow
- `cpu_sa110_proc_init()` enables clock switching; `cpu_sa110_proc_fin()` disables it again before cache shutdown.
- `cpu_sa110_do_idle()` forces the processor to MCLK through an uncacheable load, executes the wait-for-interrupt sequence, and re-enables clock switching on exit.
- `cpu_sa110_switch_mm()` calls `v4wb_flush_kern_cache_all`, then reloads TTBR and invalidates the TLB.
- `__sa110_setup()` invalidates caches/TLBs and applies the control-register template from `sa110_crval`.

## Dependencies
- Shared macros, platform hardware definitions such as `UNCACHEABLE_ADDR`, and v4 writeback helper tables.
- Generic v4 cache-flush helper `v4wb_flush_kern_cache_all`.

## Integration Points
- Registered via CPU ID `0x4401a100`.
- StrongARM-specific clock-switch behavior is part of the CPU power-management contract rather than the generic ARM shell.

## Risks
- Idle behavior depends on the uncacheable access and clock-switch CP15 operations happening in the exact documented order.
- Context switching depends on the out-of-file `v4wb_flush_kern_cache_all` ABI preserving the expected scratch registers.

## Test/Build Signals
- Build success mostly confirms helper-table references and hardware constant usage.
- Runtime validation is correct CPU detection, reliable idle/wakeup, and coherent cache/TLB behavior on SA110 systems.
