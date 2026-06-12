# Research: sources/linux/tools/testing/selftests/x86/bugs/its_sysfs.py

## Purpose
This Python test checks whether `/sys/devices/system/cpu/vulnerabilities/indirect_target_selection` reports a mitigation state consistent with CPU features, command-line options, and related vulnerability states.

## Important APIs/Data Structures
It defines expected status strings for aligned thunks, retpolines with RSB stuffing, VM-exit-only mitigation, and vulnerable state. It imports sysfs/cmdline/cpuinfo predicates and kselftest result helpers from `common.py`.

## Control Flow
The script declares a single-test plan, prints the current ITS mitigation string, lets `basic_checks_sufficient()` handle terminal common states, then applies ITS-specific policy checks in `check_mitigation()`.

## Dependencies
It depends on the vulnerability sysfs hierarchy, `/proc/cpuinfo`, `/proc/cmdline`, and the kselftest Python module.

## Integration Points
It is run directly by kselftest and also as the guest-side validator for `its_permutations.py`.

## Risks
The checks compare exact sysfs strings; kernel wording changes can cause unknown or failed statuses even if mitigation behavior is correct.

## Test/Build Signals
It emits a single kselftest pass/fail/unknown result with the found mitigation string and, on failure, the kernel command line.
