# Research: sources/linux/drivers/pmdomain/governor.c

## Purpose
This file implements generic PM-domain governors. It decides whether devices may suspend and whether domains may power down based on PM QoS latency constraints, measured suspend/resume and power on/off latencies, minimum residency, next wakeup times, CPU idle information, and always-on policy.

## Important APIs/Data Structures
It defines `simple_qos_governor`, `pm_domain_always_on_gov`, and, under `CONFIG_CPU_IDLE`, `pm_domain_cpu_gov`. Internal helpers include `default_suspend_ok`, `_default_power_down_ok`, `default_power_down_ok`, `cpu_power_down_ok`, and `cpu_system_power_down_ok`.

The governor reads per-device `struct gpd_timing_data`, per-domain `struct genpd_governor_data`, `struct genpd_power_state`, child `struct gpd_link` entries, and `struct pm_domain_data` device lists. CPU-domain behavior uses `cpuidle_devices`, CPU latency QoS, online CPU masks, and pending IPI checks.

## Control Flow
`default_suspend_ok` caches whether an individual device may suspend by combining its PM QoS resume-latency value, measured device suspend/resume latency, and child-device constraints. `update_domain_next_wakeup` collects the nearest valid wakeup time from devices and subdomains. `__default_power_down_ok` checks whether devices and subdomains can tolerate the selected state's power-off plus power-on latency, and computes a maximum off time.

`_default_power_down_ok` starts from the deepest state, optionally limits it by minimum residency and next wakeup, invalidates cached parent results, and walks toward shallower states until one satisfies latency constraints. The CPU governor first reuses default validation, then limits CPU domains by CPU wakeup/global latency QoS, the next per-CPU hrtimer, state residency, and pending IPIs. The system-sleep CPU path selects the deepest state whose on/off latency fits the global wakeup-latency constraint.

## Dependencies
The file depends on `<linux/pm_domain.h>`, PM QoS, high-resolution timers, CPU masks, cpuidle, ktime helpers, and generic PM-domain private timing fields. CPU-specific code is compiled only with `CONFIG_CPU_IDLE`.

## Integration Points
`core.c` stores a governor pointer in each `struct generic_pm_domain` during `pm_genpd_init` and calls `suspend_ok`, `power_down_ok`, and `system_power_down_ok` during runtime and system PM transitions. PM QoS notifier handling in `core.c` marks cached timing decisions stale, and device runtime PM latency measurements feed the governor data read here.

## Risks
Caching is only correct if PM QoS changes and measured latency updates mark `constraint_changed` or `max_off_time_changed`. Next-wakeup based state selection can be conservative if stale wakeup timestamps are ignored or if devices fail to report future wakeups. CPU-domain decisions depend on online CPU masks and cpuidle device state being current. Units are mixed at API boundaries: PM QoS values are in microseconds while internal comparisons use nanoseconds.

## Test/Build Signals
Build with and without `CONFIG_CPU_IDLE`. Tests should exercise no-constraint, zero-latency, child-device constraint, minimum-residency, next-wakeup, multi-state, and CPU-domain paths. Runtime validation can inspect selected `genpd->state_idx`, rejected-state counters, and behavior after PM QoS updates or latency measurements exceed cached values.
