# Research: sources/linux/tools/power/cpupower/utils/helpers/misc.c

## Purpose
This file provides miscellaneous cpupower helpers for boost control, CPU online/offline mask collection, speed formatting, perf-bias/EPP/AMD pstate writes, and x86 boost detection.

## Important APIs/Data Structures
Public APIs include `cpufreq_has_x86_boost_support`, `cpupower_set_intel_turbo_boost`, `cpupower_intel_get_perf_bias`, `cpupower_intel_set_perf_bias`, `cpupower_set_epp`, `cpupower_set_amd_pstate_mode`, `cpupower_amd_pstate_enabled`, `cpufreq_has_generic_boost_support`, `cpupower_set_generic_turbo_boost`, `get_cpustate`, `print_online_cpus`, `print_offline_cpus`, and `print_speed`.

## Control Flow
Boost detection checks AMD CPB, AMD pstate, or Intel IDA capability and reads MSR, PCI, or sysfs state accordingly. Turbo setting writes Intel `intel_pstate/no_turbo` when available and otherwise falls back to generic `cpufreq/boost`. Per-CPU settings build sysfs paths and write caller-provided values. CPU state collection walks selected CPUs and populates online/offline masks. Formatting chooses kHz/MHz/GHz units and optional rounding.

## Dependencies
The file depends on helper globals, sysfs helpers from libcpupower internals (`cpupower_read_sysfs`, `cpupower_write_sysfs`, `is_valid_path`), cpufreq driver queries, MSR helpers, PCI boost helpers, and bitmask state.

## Integration Points
`cpufreq-info.c` uses boost and formatting helpers. `cpupower-set.c` uses perf-bias/EPP/mode/turbo setters. `cpufreq-set.c` and `cpuidle-set.c` use CPU state reporting. `cpuid.c` calls `cpupower_amd_pstate_enabled` while deriving capabilities.

## Risks
Several sysfs writes use fixed buffer lengths rather than string lengths, so extra NUL bytes may be written if the sysfs handler accepts them. `print_online_cpus` and `print_offline_cpus` allocate strings and never free them. `is_valid` style capability decisions rely on global CPU info from one CPU. Intel turbo fallback can change semantics when intel_pstate is absent.

## Test/Build Signals
Build requires cpupower internal sysfs helpers and x86 helpers where enabled. Runtime tests should cover Intel turbo, generic boost, EPP writes, AMD pstate mode, perf-bias, offline CPU printing, and speed formatting thresholds with and without rounding.
