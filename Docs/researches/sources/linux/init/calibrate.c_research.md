# Research: sources/linux/init/calibrate.c

## Purpose
`calibrate.c` implements default `loops_per_jiffy` delay-loop calibration, including boot-parameter override, timer-based direct calibration, fallback convergence calibration, per-CPU caching, and architecture override hooks.

## Important APIs/data structures
- Globals: `lpj_fine`, `preset_lpj`, and per-CPU `cpu_loops_per_jiffy`.
- Boot setup: `lpj_setup()` handles `lpj=`.
- `calibrate_delay_direct()` uses `read_current_timer()` when `ARCH_HAS_READ_CURRENT_TIMER` is available.
- `calibrate_delay_converge()` estimates delay loops by watching jiffy transitions.
- Weak hooks: `calibrate_delay_is_known()` and `calibration_delay_done()`.
- Public entry: `calibrate_delay()`.

## Control flow
`calibrate_delay()` first reuses a per-CPU cached value, then checks `lpj=`, `lpj_fine`, architecture-known delay, direct timer calibration, and finally convergence calibration. Direct calibration samples timer deltas across jiffy boundaries, rejects noisy measurements, and averages stable estimates. Convergence calibration finds bounds, then refines by binary approximation.

## Dependencies
It depends on jiffies, delay primitives, SMP CPU ids, boot `__setup`, `kstrtoul`, optional `read_current_timer()`, and `HZ`.

## Integration points
The result is assigned to global `loops_per_jiffy`, which backs busy-wait delay functions. Architecture code can bypass or finalize calibration through weak hooks and `lpj_fine`.

## Risks
SMIs or long interrupts can distort measurements; direct calibration explicitly drops outliers but may fail. `lpj=` can force a wrong value. Busy waiting on jiffies assumes timer interrupts are functioning.

## Test/build signals
Build inclusion is controlled by `CONFIG_GENERIC_CALIBRATE_DELAY`. Runtime signals include boot log lines reporting skipped, timer-specific, or loop calibration and final BogoMIPS/`lpj` values.
