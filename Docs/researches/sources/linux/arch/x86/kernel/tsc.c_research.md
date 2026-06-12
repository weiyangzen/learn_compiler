# Research: sources/linux/arch/x86/kernel/tsc.c

## Purpose
This file is the main x86 Time Stamp Counter implementation for early CPU/TSC frequency discovery, `sched_clock()` conversion, clocksource registration, suspend/resume continuity, and policy around whether TSC is stable enough to trust.

## Important APIs/data structures
- `cpu_khz`, `tsc_khz`: exported global frequency values used by delay loops and timekeeping.
- `struct cyc2ns`: per-CPU conversion state with double-buffered `cyc2ns_data` and a `seqcount_latch_t` so `sched_clock()` can convert TSC cycles to nanoseconds without heavy locking.
- `native_sched_clock()`, `sched_clock()`, `native_sched_clock_from_tsc()`: fast-path TSC-backed scheduler clock APIs.
- `native_calibrate_tsc()`, `native_calibrate_cpu_early()`, `native_calibrate_cpu()`, `pit_hpet_ptimer_calibrate_cpu()`: frequency calibration entry points using CPUID, MSRs, PIT, HPET, and ACPI PM timer.
- `clocksource_tsc_early`, `clocksource_tsc`: early and final TSC clocksource registrations with watchdog, suspend, and VDSO mode hooks.
- `mark_tsc_unstable()`, `check_tsc_unstable()`, `unsynchronized_tsc()`: stability policy and exported status.
- `detect_art()`: populates `art_base_clk` when Always Running Timer metadata is usable.

## Control flow
- Early boot parses `tsc_early_khz` and `tsc=`/`notsc` boot parameters, which can force calibration, disable watchdog behavior, or mark TSC unstable up front.
- `tsc_early_init()` runs if the feature exists and the system is not in the early UV path. It calls `determine_cpu_tsc_frequencies(true)` and, on success, enables TSC-backed `sched_clock()` via `tsc_enable_sched_clock()`.
- Frequency discovery prefers hardware-reported data: CPUID leaf `0x15`/`0x16`, `cpu_khz_from_msr()`, then quick PIT calibration. Later boot can fall back to slower PIT/HPET/PM timer calibration.
- `cyc2ns_init_boot_cpu()` and `cyc2ns_init_secondary_cpus()` seed per-CPU conversion parameters so `native_sched_clock()` can convert `rdtsc()` to ns with `__cycles_2_ns()`.
- `tsc_init()` upgrades early calibration if needed, enables IRQ time accounting, computes fine delay calibration, checks reliability heuristics, registers `clocksource_tsc_early`, and probes ART.
- `init_tsc_clocksource()` either directly registers `clocksource_tsc` when frequency is known or schedules delayed refinement work. `tsc_refine_calibration_work()` remeasures against HPET/PM timer, updates `tsc_khz`, pushes the new scale to all CPUs, and swaps from early to final clocksource.
- Suspend/resume uses `tsc_save_sched_clock_state()` and `tsc_restore_sched_clock_state()` to preserve `sched_clock()` continuity even when firmware resets TSC across sleep.
- CPU frequency notifier logic rescales `loops_per_jiffy`/`tsc_khz` on UP and marks TSC unstable on SMP or when loops are not constant.

## Dependencies
- Linux timekeeping, delay, cpufreq, clocksource, static key/call, per-CPU, and timer infrastructure.
- x86 hardware helpers from CPUID, APIC, HPET, PM timer, MSR, topology, hypervisor, UV, and SEV headers.
- External routines defined elsewhere but clearly consumed here include `cpu_khz_from_msr()`, `tsc_verify_tsc_adjust()`, `tsc_store_and_check_tsc_adjust()`, `lapic_update_tsc_freq()`, `clocksource_register_khz()`, and VDSO clock mode plumbing.

## Integration points
- `x86_platform.calibrate_cpu` and `x86_platform.calibrate_tsc` default to functions from this file via `x86_init.c`.
- `mark_tsc_unstable()` is a central integration point for watchdog, cpufreq, sync, and boot-parameter failures.
- `core_initcall(cpufreq_register_tsc_scaling)` installs cpufreq integration; `device_initcall(init_tsc_clocksource)` defers final clocksource setup until later init stages.
- The file coordinates closely with `tsc_sync.c` through `tsc_async_resets`, `tsc_verify_tsc_adjust()`, and `tsc_store_and_check_tsc_adjust()`.
- `clocksource_tsc` advertises `VDSO_CLOCKMODE_TSC`, so user-visible fast time reads depend on this file’s stability decisions.

## Risks
- Calibration is heuristic-heavy and sensitive to SMIs, virtualization artifacts, missing legacy timers, and incorrect firmware timer programming.
- Several paths intentionally keep using TSC for `sched_clock()` even after instability because performance is prioritized over perfect monotonicity for scheduling; that is a deliberate tradeoff.
- Suspend/resume and cpufreq paths update per-CPU conversion factors dynamically; any mismatch can create time jumps or wrong delay-loop scaling.
- ART enablement is gated by strict conditions, especially no hypervisor and no asynchronous resets, indicating known failure modes if used too broadly.

## Test/build signals
- Build/init signals: `early_param("tsc_early_khz", ...)`, `__setup("notsc", ...)`, `__setup("tsc=", ...)`, `core_initcall(...)`, and `device_initcall(...)` show this file is exercised across boot phases.
- Runtime log messages are explicit for fast PIT calibration, PIT/HPET/PMTIMER failures, refined calibration, watchdog instability, and detected MHz values.
- Exported symbols such as `cpu_khz`, `tsc_khz`, `check_tsc_unstable`, `mark_tsc_unstable`, and `recalibrate_cpu_khz` indicate downstream kernel subsystems rely on this implementation.
