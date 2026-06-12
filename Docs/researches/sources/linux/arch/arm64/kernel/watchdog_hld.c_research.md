# Research: sources/linux/arch/arm64/kernel/watchdog_hld.c

## Purpose
- Provides arm64 hard-lockup detector support based on PMU NMIs and cpufreq-informed sampling periods.

## Important APIs/Data Structures
- `hw_nmi_get_sample_period(int watchdog_thresh)` computes the PMU sampling period.
- `arch_perf_nmi_is_available()` reports whether PMU interrupts are truly NMI-capable.
- `watchdog_freq_notifier_callback` and `watchdog_perf_update_period` adjust periods when cpufreq policies appear.
- `watchdog_freq_notifier` registers for `CPUFREQ_POLICY_NOTIFIER`.

## Control Flow
- Computes the initial sample period from `cpufreq_get_hw_max_freq(cpu)` or a conservative `SAFE_MAX_CPU_FREQ`.
- On cpufreq policy creation, runs a function on each policy CPU to update the hard-lockup detector period using the real maximum frequency.
- `arch_perf_nmi_is_available` rejects pseudo-working setups where perf starts but PMU interrupts are not NMIs.

## Dependencies
- Depends on cpufreq, NMI infrastructure, and the arm PMU perf implementation.

## Integration Points
- Feeds the generic hardlockup detector with arm64-specific period and NMI availability logic.
- Serializes with lockup-detector start/stop paths through cpufreq notifier timing.

## Risks
- Using a safe fallback maximum frequency avoids excessive timeout inflation on slower systems without cpufreq, but it is still a heuristic.
- The notifier comments document a race where events created before cpufreq registration would otherwise keep stale SAFE_MAX periods.

## Test/Build Signals
- `core_initcall(init_watchdog_freq_notifier)` is the activation point.
- `arm_pmu_irq_is_nmi()` is the decisive runtime capability check for hard-lockup validity.
