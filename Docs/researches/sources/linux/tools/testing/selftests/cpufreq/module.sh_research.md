# Research: sources/linux/tools/testing/selftests/cpufreq/module.sh

## Purpose
Tests cpufreq driver and governor modules through insmod/rmmod, driver initialization, governor use, and module ordering scenarios.

## Important APIs/Data Structures
Defines test_basic_insmod_rmmod(), module_driver_test_single(), module_driver_test(), find_gov_name(), module_governor_test_single(), module_governor_test(), and module_test().

## Control Flow
The script checks module files, performs basic insert/remove, inserts drivers with optional CPU hotplug around registration, runs cpufreq_basic_tests, verifies governor modules cannot be removed while active, and tests driver-before-governor plus governor-before-driver ordering.

## Dependencies
Requires root, insmod/rmmod, module files in the working directory, cpufreq sysfs, and helper libraries for CPU and governor operations.

## Integration Points
Invoked by main.sh when -t modtest is selected with -d and/or -g arguments.

## Risks
Loading arbitrary modules and offlining CPUs is system-invasive. Several failures only print and return rather than failing the whole shell immediately, so caller behavior matters.

## Test/Build Signals
Expected pass includes successful insmod/rmmod cycles and warnings only when a used governor module can unexpectedly be removed.
