# Research: sources/linux/arch/mips/mti-malta/malta-time.c

## Purpose
Initializes Malta timekeeping and timer interrupt routing. It estimates CPU and GIC frequencies from RTC transitions, configures RTC state, selects CP0 timer/perf/FDC interrupt lines, and updates DT timer frequency when needed.

## Important APIs/data structures
- Dispatch shims: `mips_timer_dispatch()` and `mips_perf_dispatch()`.
- Frequency helpers: `freqround()` and `estimate_frequencies()`.
- Clock APIs: `read_persistent_clock64()`, `get_c0_fdc_int()`, `get_c0_perfcount_int()`, `get_c0_compare_int()`.
- DT update state: `gic_frequency`, `gic_frequency_prop`, and `update_gic_frequency_dt()`.
- `plat_time_init()` is the platform entry point.

## Control flow
`plat_time_init()` initializes the RTC, measures counter deltas across RTC second boundaries, derives `mips_hpt_frequency` and optional `gic_frequency`, prints rounded frequencies, sets up PIT support when configured, and updates or probes the GIC timer clock source when present. Interrupt-selection helpers choose between VEIC, GIC, and plain CPU interrupt wiring.

## Dependencies
Relies on CMOS/RTC access, MIPS CP0 count/perf registers, optional GIC support, OF property updates, and generic timer helpers.

## Integration points
This file is Malta’s timing backend and provides exported interrupt-selection helpers used by other timing or profiling code. It also patches the live device tree with a measured GIC frequency.

## Risks
Frequency estimation uses RTC edge timing and assumes stable counter behavior across virtualization and hardware variants. Bad measurements propagate into scheduler and timer calibration.

## Test/build signals
Boot-time printed CPU/GIC frequencies are the clearest runtime signals. `CONFIG_I8253` and `CONFIG_CLKSRC_MIPS_GIC` materially change the built behavior.
