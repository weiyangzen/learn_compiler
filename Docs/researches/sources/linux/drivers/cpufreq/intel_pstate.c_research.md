# Research: sources/linux/drivers/cpufreq/intel_pstate.c

## Purpose
`intel_pstate.c` is Intel's native CPU performance scaling driver for x86. It supports two operating models: an active `intel_pstate` driver that owns policy decisions itself, and a passive `intel_cpufreq` mode that exposes a cpufreq-style target/fast-switch interface while still using Intel-specific MSR and HWP mechanics.

## Important APIs/data structures
- `struct cpudata` is the core per-CPU state: current policy mode, sampled APERF/MPERF/TSC data, pstate limits, EPP/HWP cache, scheduler hooks, and hybrid-capacity data.
- `struct pstate_data`, `struct sample`, `struct vid_data`, and `struct global_params` hold frequency ratios, recent utilization samples, voltage metadata, and global sysfs tunables.
- `struct pstate_funcs` abstracts CPU-family-specific MSR encodings via callbacks such as `get_max`, `get_min`, `get_turbo`, `get_val`, and scaling helpers.
- Main cpufreq drivers are `intel_pstate` and `intel_cpufreq`; both reuse common limit, init, suspend, and HWP helper code.

## Control flow
- `intel_pstate_init()` validates vendor/model support, rejects platforms with firmware-owned P-state control, chooses HWP vs legacy behavior, allocates `all_cpu_data`, exposes sysfs knobs, and registers either `intel_pstate` or `intel_cpufreq`.
- Per-policy init runs through `__intel_pstate_cpu_init()` and then mode-specific init (`intel_pstate_cpu_init()` or `intel_cpufreq_cpu_init()`), which populate policy limits, transition metadata, HWP caches, and QoS constraints.
- Active mode uses `intel_pstate_set_policy()` plus scheduler update hooks (`intel_pstate_update_util()` or `intel_pstate_update_util_hwp()`) to derive target performance from runtime utilization samples.
- Passive mode uses `intel_cpufreq_target()`, `intel_cpufreq_fast_switch()`, or `intel_cpufreq_adjust_perf()` to translate target frequencies or scheduler performance requests into HWP requests or `MSR_IA32_PERF_CTL` writes.
- Sysfs status switching via `intel_pstate_update_status()` can move between `off`, `active`, and `passive` by unregistering/registering the appropriate driver.

## Dependencies
- CPUFreq core, frequency QoS, scheduler update-util hooks, tracepoints, thermal hooks, topology/hybrid-capacity helpers, and arch helpers like `arch_set_max_freq_ratio()`.
- Heavy x86 MSR/CPUID dependencies: HWP, APERF/MPERF, PERF_CTL, power control MSRs, and CPU model matching tables.
- Optional ACPI integration for `_PSS`, `_PPC`, CPPC, and platform power-management exclusion logic.

## Integration points
- Integrates with cpufreq governors in passive mode and bypasses them in active mode through `.setpolicy`.
- Updates scheduler capacity and perf-domain registration for hybrid Intel CPUs.
- Exposes tunables through a dedicated `intel_pstate` sysfs group, including turbo and EPP preferences.
- Hooks suspend/resume, CPU hotplug, and per-policy QoS constraints.

## Risks
- Behavior is highly mode-dependent: active, passive, HWP, and non-HWP paths all differ materially.
- Firmware conflicts are explicitly guarded against; forcing the driver on unsupported platforms risks double ownership of P-states.
- Hybrid-capacity and EPP/HWP cache handling are subtle and easy to regress during refactors.
- Incorrect MSR programming can affect minimum/maximum performance, turbo, SMT sibling behavior, or suspend/resume stability.

## Test/build signals
- Build-time signals are the large x86/ACPI feature matrix and many `CONFIG_ACPI` conditional paths.
- Runtime self-checks include CPU-ID matching, MSR validity checks, HWP/EPP capability checks, and firmware-ownership rejection.
- Tracepoints (`trace/events/power.h`) and abundant `pr_debug()` paths indicate expected observability for runtime validation.
