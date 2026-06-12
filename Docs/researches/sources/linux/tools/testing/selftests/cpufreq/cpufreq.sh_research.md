# Research: sources/linux/tools/testing/selftests/cpufreq/cpufreq.sh

## Purpose
Implements the core cpufreq sanity operations: sysfs dumps, write-back of writable attributes, frequency shuffling, basic tests, and suspend/hibernate verification.

## Important APIs/Data Structures
Defines cpu_should_have_cpufreq_directory(), for_each_policy(), read_cpufreq_files_in_dir(), update_cpufreq_files_in_dir(), find_current_freq(), set_cpu_frequency(), test_all_frequencies(), shuffle_frequency_for_all_cpus(), cpufreq_basic_tests(), and do_suspend().

## Control Flow
Basic tests count managed CPUs, print unmanaged warnings, read/update cpufreq files, hotplug CPUs, iterate all available frequencies under userspace governor, and shuffle governors. Suspend paths sleep or hibernate then rerun basic tests.

## Dependencies
Requires $SYSFS, $CPUROOT, $CPUFREQROOT, cpufreq sysfs policies, optional userspace governor and scaling_available_frequencies, rtcwake for RTC modes, and ktap helper functions from main.sh.

## Integration Points
This is the central library called by main.sh and by governor/module/special tests for shared cpufreq operations.

## Risks
Writing each readable+writable sysfs attribute back to itself can still trigger driver side effects. Frequency tests depend on userspace governor availability and mutable policies.

## Test/Build Signals
Failures are reported through ktap_exit_fail_msg or by nonzero command status in main.sh; successful basic tests produce a verbose cpufreq_selftest dump.
