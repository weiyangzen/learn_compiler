# Research: sources/linux/arch/sparc/kernel/time_64.c

## Purpose
This file implements SPARC64 timer, clocksource, clockevent, delay-loop, sched_clock, cpufreq-adjusted clock-tick reporting, and RTC-device probing. It abstracts several timer implementations (`tick`, `stick`, and Hummingbird’s memory-mapped `hbtick`) and selects the right one early in boot.

## Important APIs/data structures
- Timer operation abstraction: `struct sparc64_tick_ops`, global `tick_ops`, concrete `tick_operations`, `stick_operations`, `hbtick_operations`.
- Clockevent/clocksource objects: `sparc64_clockevent`, per-CPU `sparc64_events`, `clocksource_tick`.
- Main entry points: `time_init_early()`, `time_init()`, `setup_sparc64_timer()`, `timer_interrupt()`, `sched_clock()`, `read_current_timer()`, `udelay()`, `__delay()`.
- Frequency tracking: `sparc64_get_clock_tick()`, per-CPU `sparc64_freq_table`, cpufreq notifier.
- RTC support: `rtc_probe()`, `bq4802_probe()`, `mostek_probe()`, `clock_init()`, plus `rtc_cmos_device`, `rtc_bq4802_device`, `m48t59_rtc`, `rtc_sun4v_device`, `rtc_starfire_device`.

## Control flow
- `time_init_early()` selects and initializes the appropriate tick backend based on `tlb_type` and whether the CPU is Hummingbird, then patches `get_tick` call sites to use `%tick` or `%stick`.
- `time_init()` derives frequency-based multipliers, registers the clocksource, computes clockevent mult/shift limits, and performs the boot CPU timer setup.
- `setup_sparc64_timer()` temporarily disables interrupts, invokes `tick_operations.init_tick()`, restores PSTATE, clones the template clockevent into the current CPU’s per-CPU instance, and registers it.
- The timer interrupt clears the relevant softint bit, increments per-CPU IRQ stats, and invokes the per-CPU clockevent handler.
- Delay helpers spin using the current tick source.
- `clock_init()` chooses RTC exposure strategy by platform: Starfire and Sun4v use direct platform devices, otherwise OF platform drivers register CMOS, Mostek, or BQ4802-backed devices.
- If cpufreq is enabled, a notifier rescales `cpu_data(cpu).clock_tick` against a saved reference frequency.

## Dependencies
- Generic Linux timekeeping, clocksource/clockevent, RTC, cpufreq, platform, and sched_clock subsystems.
- SPARC64-specific processor registers, hypervisor detection, and code-patching infrastructure.
- Firmware device tree access for CPU and RTC frequency discovery.

## Integration points
- Consumed by SMP bring-up (`setup_sparc64_timer()` is called for secondaries in `smp_64.c`).
- Tick operation selection affects delay loops, sched_clock, clocksource reads, and xcall tick synchronization.
- Exports `tick_ops`, `profile_pc`, `cmos_regs`, `sparc64_get_clock_tick`, `__delay`, and `udelay`.

## Risks
- Hardware errata workarounds are embedded in compare-register programming and tick-protection handling.
- Runtime instruction patching in `get_tick_patch()` must be exact or timing reads will fail unpredictably.
- Multiple timer backends and platform-specific RTC choices make this code broad and hardware-sensitive.
- Interrupt masking and PSTATE manipulation during timer setup are low-level and must remain synchronized with trap behavior.

## Test/build signals
- Runtime signals include successful early tick selection, correct clocksource/clockevent registration logs, working per-CPU timer interrupts, sensible `sched_clock()`, and RTC device appearance.
- Cpufreq-enabled systems should show clock-tick adjustments without timekeeping regressions.
- Build signals include optional `CONFIG_CPU_FREQ` and SMP export/use of `profile_pc`.
