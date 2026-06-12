# Research: sources/linux/tools/testing/selftests/cpu-hotplug/cpu-on-off-test.sh

## Purpose
Tests CPU online/offline sysfs controls in either a limited one-CPU cycle or a full all-hotpluggable-CPU cycle.

## Important APIs/Data Structures
Defines prerequisite(), hotpluggable_cpus(), cpu_is_online/offline(), online_cpu(), offline_cpu(), expectation wrappers, and all-CPU online/offline helpers around /sys/devices/system/cpu/cpu*/online.

## Control Flow
After root/sysfs/hotplug checks and taskset pinning, default mode offlines and onlines one CPU while preserving state; -a mode onlines all offline CPUs, offlines online hotpluggable CPUs except one reserve CPU, then restores them online.

## Dependencies
Requires root, mounted sysfs, more than one online CPU, writable cpu*/online files, taskset, grep, awk, and bash.

## Integration Points
Run by the cpu-hotplug selftest Makefile and reports skip code 4 for unsupported or unsafe environments.

## Risks
CPU hotplug is disruptive and can affect system scheduling; the script reserves one CPU but failures during the full path may leave CPUs offline.

## Test/Build Signals
Exit 0 means every expected online/offline transition matched state; exit 4 means skipped prerequisites; exit 1 indicates a transition unexpectedly succeeded, failed, or left the wrong state.
