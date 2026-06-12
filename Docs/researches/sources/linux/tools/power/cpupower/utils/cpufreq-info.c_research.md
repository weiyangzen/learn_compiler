# Research: sources/linux/tools/power/cpupower/utils/cpufreq-info.c

## Purpose
This file implements `cpupower frequency-info`, the read-only cpufreq reporting command. It can print the active driver, policy, governors, hardware limits, current kernel or hardware frequency, stats, boost state information, EPP, latency, and AMD pstate performance data.

## Important APIs/Data Structures
The command entry is `cmd_freq_info`. It consumes global `cpus_chosen`, `base_cpu`, and `cpupower_cpu_info`. It calls libcpufreq APIs such as `cpufreq_get_policy`, `cpufreq_get_driver`, `cpufreq_get_hardware_limits`, `cpufreq_get_freq_kernel`, `cpufreq_get_stats`, and `cpufreq_get_available_governors`, plus helper APIs for boost/MSR/AMD pstate reporting. `info_opts` maps long options to output modes.

## Control Flow
Argument parsing permits at most one output-specific option, with `--debug` as the default. If no CPU mask is provided, the command analyzes only `base_cpu`; `--proc` rejects an explicit CPU list and prints a legacy `/proc/cpufreq` style summary over counted CPUs. For each selected online CPU, it prints a heading and dispatches to one getter based on the selected mode. Debug mode chains most of the individual getters.

## Dependencies
It depends on libcpufreq headers, sysfs CPU online helpers, cpupower helper state, the bitmask helper, x86 MSR/CPUID helper functionality, and gettext macros. Hardware-frequency and boost paths depend on x86 capabilities and root/MSR access.

## Integration Points
The top-level dispatcher invokes `cmd_freq_info` for `frequency-info`. Generic helpers provide speed/duration formatting and CPU capability detection. AMD pstate and Intel turbo details come from helper modules, and sysfs online status filters unavailable CPUs.

## Risks
The list-walking idiom advances linked-list pointers before calling the corresponding `put` function, so freeing may depend on libcpufreq tolerating non-head pointers. Some getters print partial output before returning errors. `get_latency` returns unsupported when EPP exists, which is counterintuitive and may reflect command-specific semantics. Hardware/MSR paths can fail without root or kernel module support.

## Test/Build Signals
Build requires libcpufreq and cpupower helper symbols. Runtime smoke tests include `cpupower frequency-info`, `--driver`, `--hwlimits --human`, `--freq`, `--boost`, and `--proc` on systems with online and offline CPUs. x86 boost tests should cover Intel, AMD legacy CPB, AMD pstate, and generic `/sys/devices/system/cpu/cpufreq/boost` systems.
