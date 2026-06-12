# Research: sources/linux/arch/mips/kernel/time.c

## Purpose
- Supplies common MIPS time initialization and optional CPU-frequency-aware delay calibration maintenance.
- Exports shared timer-related state such as `rtc_lock`, `perf_irq`, and `mips_hpt_frequency`.

## Important APIs/Data Structures
- `cpufreq_callback()` rescales `loops_per_jiffy` and per-CPU `udelay_val` across frequency transitions.
- `cpufreq_notifier` and `register_cpufreq_notifier()` wire that behavior into the cpufreq core.
- `cpu_has_mfc0_count_bug()` encodes a list of CPUs whose Count register cannot safely back the clocksource in some cases.
- `time_init()` calls platform time setup then chooses clockevent/clocksource initialization.

## Control Flow
- On cpufreq-enabled builds, boot registers a transition notifier which snapshots baseline LPJ values once and rescales them on later transitions.
- `time_init()` runs `plat_time_init()`, initializes the R4K clockevent, and only enables the Count-based clocksource if hardware quirks permit.

## Dependencies
- Depends on cpufreq, clockevent/clocksource initialization helpers, platform `plat_time_init()`, and CPU type/feature queries.

## Integration Points
- Exported globals are consumed by timer, RTC, and profiling code elsewhere in the architecture.
- Clocksource/clockevent decisions here affect SMP count synchronization and interrupt timing elsewhere in this file set.

## Risks
- Delay-loop rescaling must stay consistent across online CPUs and policy masks or busy-wait timing drifts.
- The Count-register bug whitelist is static; missed CPUs could expose unstable timekeeping.

## Test/Build Signals
- `core_initcall(register_cpufreq_notifier)` is the cpufreq integration signal.
- Runtime signals are correct boot-time time initialization and stable delay calibration across frequency changes.
