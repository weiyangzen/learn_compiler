# Research: sources/linux/include/trace/events/power.h

## Purpose
Defines the main `power` trace system for CPU idle/frequency, P-state samples, device PM callbacks, suspend/resume, wakeup sources, power domains, PM QoS, device PM QoS, and guest halt polling.

## Important APIs/Data Structures
Event classes include `cpu`, optional `psci_domain_idle`, `wakeup_source`, `power_domain`, `cpu_latency_qos_request`, `pm_qos_update`, and `dev_pm_qos_request`. Named events include `cpu_idle`, `cpu_idle_miss`, `pstate_sample`, `cpu_frequency`, `cpu_frequency_limits`, `device_pm_callback_start/end`, `suspend_resume`, wakeup-source activate/deactivate, power-domain target, PM QoS add/update/remove, flags updates, and `guest_halt_poll_ns`.

## Control Flow
Power-management call sites emit transitions and callbacks as state changes occur. The tracepoints snapshot CPU IDs, state/frequency values, device names, callback names, error codes, wakeup-source names, PM QoS targets, and guest halt-poll timing.

## Dependencies
Includes `linux/cpufreq.h`, `linux/ktime.h`, `linux/pm_qos.h`, `linux/tracepoint.h`, and `linux/trace_events.h`; optional sections depend on `CONFIG_ARM_PSCI_CPUIDLE`, `CONFIG_PM_SLEEP`, and `CONFIG_ARCH_OMAP2PLUS`.

## Integration Points
This is a central kernel trace ABI for power analysis, used by cpuidle/cpufreq, suspend/resume, runtime PM-adjacent flows, wakeup-source tracking, PM QoS code, and virtualization halt-poll tuning.

## Risks
Event availability varies by configuration. Device and callback names expose subsystem timing details. Interpretation requires correlating events across CPUs and with scheduler/IRQ traces.

## Test/Build Signals
Build validation should cover optional config sections. Runtime signals include `power:cpu_idle`, `power:cpu_frequency`, suspend/resume callback events, and PM QoS events under relevant workloads.
