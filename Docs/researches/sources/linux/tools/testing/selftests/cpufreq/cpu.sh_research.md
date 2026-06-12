# Research: sources/linux/tools/testing/selftests/cpufreq/cpu.sh

## Purpose
Provides CPU enumeration and hotplug helper functions for cpufreq tests.

## Important APIs/Data Structures
Defines include guard FILE_CPU, for_each_cpu(), for_each_non_boot_cpu(), offline_cpu(), online_cpu(), reboot_cpu(), reboot_cpus(), print_unmanaged_cpus(), and count_cpufreq_managed_cpus().

## Control Flow
Helpers enumerate $CPUROOT/cpu* entries, apply callback functions, toggle non-boot CPU online files, and count CPUs with cpufreq directories.

## Dependencies
Requires $CPUROOT to be set by main.sh, writable cpu*/online files for hotplug helpers, ls, grep, seq, and cpufreq.sh for related checks.

## Integration Points
Sourced by cpufreq.sh, governor.sh, module.sh, special-tests.sh, and main.sh to share CPU iteration behavior.

## Risks
Regexes such as cpu[1-9].* exclude cpu0 and rely on naming conventions; hotplug helpers do not rollback on partial failure.

## Test/Build Signals
The functions print Online/Offline activity and contribute failures indirectly when callers observe bad cpufreq state after reboot_cpus().
