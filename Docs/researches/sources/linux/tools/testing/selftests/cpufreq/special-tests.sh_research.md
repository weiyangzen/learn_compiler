# Research: sources/linux/tools/testing/selftests/cpufreq/special-tests.sh

## Purpose
Contains stress and regression scenarios for reported cpufreq governor and hotplug races.

## Important APIs/Data Structures
Defines __simple_lockdep(), simple_lockdep(), __concurrent_lockdep(), concurrent_lockdep(), quick_shuffle(), governor_race(), hotplug_with_updates_cpu(), and hotplug_with_updates().

## Control Flow
Special tests switch governors, read ondemand files, run concurrent governor changes, rapidly tee governors to all policies, or hotplug non-boot CPUs while repeatedly updating scaling_min_freq.

## Dependencies
Requires governors such as ondemand, conservative, and userspace, writable cpufreq policy files, sudo for quick_shuffle tee commands, and CPU hotplug support.

## Integration Points
Selected by main.sh using sptest1 through sptest4 and shares helpers from cpu.sh, cpufreq.sh, and governor.sh.

## Risks
These are intentionally racy and disruptive; they can produce large numbers of background jobs and may leave CPU or governor state changed on interruption.

## Test/Build Signals
Most checks rely on kernel lockdep or crash absence rather than detailed user-space assertions; nonzero shell failures surface through main.sh's pipeline status.
