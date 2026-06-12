# Research: sources/linux/drivers/cpufreq/powernow-k6.c

## Purpose
- Provides `cpufreq` support for AMD K6-2+ and K6-3+ processors by programming the PowerNow I/O port and EPMR MSR.
- Converts between multiplier encodings and cpufreq-visible frequencies.

## Important APIs/Data Structures
- `clock_ratio[]`: cpufreq frequency table keyed by K6 multiplier encodings.
- `index_to_register[]` and `register_to_index[]`: map cpufreq table slots to hardware bit patterns.
- Module parameters `bus_frequency` and `max_multiplier`.
- `struct cpufreq_driver powernow_k6_driver`.

## Control Flow
- `powernow_k6_init()` matches supported x86 CPUs, reserves the PowerNow I/O region, and registers the driver.
- `powernow_k6_cpu_init()` runs only on CPU0, infers the active multiplier from `cpu_khz` or module parameters, derives bus frequency, and fills `clock_ratio[]` with usable frequencies.
- `powernow_k6_target()` validates the requested multiplier against `max_multiplier` and calls `powernow_k6_set_cpu_multiplier()`.
- The low-level setter disables interrupts, disables caching, enables the PowerNow port via `MSR_K6_EPMR`, writes the new multiplier bits, and restores state.
- `powernow_k6_cpu_exit()` drives the CPU back to the maximum multiplier before teardown.

## Dependencies
- x86 MSR access (`wrmsr`, `read_cr0`, `write_cr0`).
- I/O region management and `inl`/`outl`.
- The cpufreq core's table verification and transition helpers.

## Integration Points
- Registers as `"powernow-k6"` and exposes a standard cpufreq frequency table.
- Uses `x86_cpu_id` matching plus a reserved I/O port window (`0xfff0`).

## Risks
- Hardware programming is invasive: it toggles cache disable, interrupts, and an undocumented-looking I/O port window.
- Frequency discovery depends on matching `cpu_khz` against a hard-coded table; unknown bins fall back to module-parameter overrides or fail.
- Only CPU0 is supported.

## Test/Build Signals
- Build-time signal is the `MODULE_DEVICE_TABLE(x86cpu, powernow_k6_ids)`.
- Runtime success requires `request_region()` on the PowerNow port and prints explicit errors for invalid module parameters.
- The driver uses `cpufreq_generic_frequency_table_verify`, so basic table validation happens through the cpufreq core.
