# Research: sources/linux/tools/testing/selftests/cpu-hotplug/Makefile

## Purpose
Registers the CPU hotplug shell selftest and a full-test convenience target.

## Important APIs/Data Structures
Declares TEST_PROGS := cpu-on-off-test.sh, includes ../lib.mk, and defines run_full_test to invoke the script with -a.

## Control Flow
Normal kselftest execution runs the script once; run_full_test manually runs the all-CPU path and prints PASS/FAIL text.

## Dependencies
Depends on bash, sysfs CPU hotplug support, and the shared kselftest lib.mk.

## Integration Points
Connects cpu-on-off-test.sh to the tools/testing/selftests runner.

## Risks
The full target can offline many CPUs and is more disruptive than the default script mode.

## Test/Build Signals
Build has no binaries; runtime success is the script's exit code and run_full_test's printed status.
