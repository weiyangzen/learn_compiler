# Research: sources/linux/arch/powerpc/kernel/tau_6xx.c

## Purpose
Implements thermal monitoring for classic 6xx/7xx PowerPC CPUs that expose a Thermal Assist Unit (TAU), including threshold management, interrupt/workqueue-based updates, and simple exported temperature accessors.

## Important APIs/data structures
- `struct tau_temp tau[NR_CPUS]`: per-CPU low/high threshold window, growth flag, and interrupt count.
- `set_thresholds()`: programs THRM1/THRM2 with the current low/high window.
- `TAUupdate()`: reacts to threshold crossings and expands the window.
- `TAUException`: interrupt handler when `CONFIG_TAU_INT` is enabled.
- `tau_timeout()`: periodic worker-side shrink/update pass.
- `tau_work_func()`: reschedules periodic shrink work.
- `TAU_init()`: initcall that probes support and starts monitoring.
- Exported readers:
  `cpu_temp_both()`, `cpu_temp()`, `tau_interrupts()`.

## Control flow
- `TAU_init()` verifies `CPU_FTR_TAU`, chooses interrupt-driven mode only for supported platforms (`ppc750` with `CONFIG_TAU_INT`), allocates an ordered workqueue, initializes each CPU’s thresholds with `on_each_cpu()`, and queues the periodic worker.
- Threshold crossings call `TAUupdate()`, which widens the window around the observed temperature and records that it grew.
- `tau_timeout()` optionally polls when interrupts are disabled, stops sensor comparisons, shrinks the window back toward `min_window` when possible, reprograms thresholds, and restarts the hardware comparison interval.
- The workqueue sleeps `shrink_timer` milliseconds, runs `tau_timeout()` on all CPUs, and requeues itself forever.

## Dependencies
- TAU SPR definitions (`SPRN_THRM1/2/3`) and CPU feature detection.
- SMP execution helpers (`on_each_cpu()`), ordered workqueues, and optional interrupt registration.

## Integration points
- Self-contained thermal support for older PowerPC cores; exports simple per-CPU temperature and interrupt counters for other code or diagnostics.

## Risks
- Algorithm is heuristic and the file comments note missing calibration and more advanced power management.
- The worker requeues itself indefinitely, so lifecycle assumptions are tied to early boot and system lifetime.
- Hardware/platform filtering is narrow for interrupt mode, leaving polling mode as fallback.

## Test/build signals
- Build signals:
  optional interrupt path under `CONFIG_TAU_INT`; initcall only activates when `CPU_FTR_TAU` exists.
- Runtime signals:
  boot prints show whether interrupts or workqueue mode is active; debug prints mark threshold crossings.
- Useful validation:
  TAU-capable hardware, interrupt vs polling behavior, stable periodic updates, and sanity of exported temperature windows.
