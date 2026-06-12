# Research: sources/linux/drivers/cpufreq/loongson2_cpufreq.c

## Purpose
This is the cpufreq driver for Loongson-2F processors. It programs CPU rate changes through Loongson-specific helpers and optionally replaces the platform's `cpu_wait` routine with a Loongson-specific implementation.

## Important APIs/data structures
- `loongson2_cpufreq_driver` uses a standard cpufreq table path with `.target_index`, `.verify`, `.init`, and generic `.get`.
- `loongson2_cpufreq_notifier_block` updates `current_cpu_data.udelay_val` after transitions.
- `loongson2_cpu_wait()` is a custom idle/wait implementation guarded by `loongson2_wait_lock`.
- The source depends on an externally defined `loongson2_clockmod_table`.

## Control flow
- `cpufreq_init()` registers a lightweight platform driver, registers the cpufreq transition notifier, then registers the cpufreq driver itself. If successful and `nowait` is unset, it swaps `cpu_wait` with `loongson2_cpu_wait()`.
- `loongson2_cpufreq_cpu_init()` derives concrete table frequencies from `cpu_clock_freq`, restores full rate with `loongson2_cpu_set_rate()`, and calls `cpufreq_generic_init()`.
- `loongson2_cpufreq_target()` computes the target frequency from the table's `driver_data` divisor and calls `loongson2_cpu_set_rate()`.
- `cpufreq_exit()` restores the original wait function, unregisters notifier and driver, and unregisters the platform driver.

## Dependencies
- Loongson architecture support (`asm/mach-loongson2ef/loongson.h`), cpufreq core, platform driver registration, and architecture idle hooks.

## Integration points
- Installs a `CPUFREQ_TRANSITION_NOTIFIER` to keep delay-loop calibration synchronized with frequency changes.
- Uses a platform driver name/id of `loongson2_cpufreq` mostly as registration plumbing rather than for rich probe logic.

## Risks
- The wait-function override changes global architecture behavior and could interact badly with other idle code.
- The source comments acknowledge that `loongson2_cpu_wait()` may need stricter interrupt-context handling.
- No explicit `cpufreq_freq_transition_begin/end()` calls appear in the target path; correctness depends on the cpufreq core's `target_index` wrapping and the platform helper behavior.

## Test/build signals
- Runtime signal is the banner `Loongson-2F CPU frequency driver`.
- Module parameter `nowait` materially changes behavior and should be covered.
- Useful checks are successful table population, correct `udelay_val` refresh after `CPUFREQ_POSTCHANGE`, and restoration of the original `cpu_wait` on unload.
