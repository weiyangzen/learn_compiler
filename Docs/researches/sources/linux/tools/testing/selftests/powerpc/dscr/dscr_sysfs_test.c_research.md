# Research: sources/linux/tools/testing/selftests/powerpc/dscr/dscr_sysfs_test.c

## Purpose
Validates that per-CPU DSCR sysfs defaults reflect the global `dscr_default` value.

## Important APIs/Data Structures
Defines `check_cpu_dscr_default`, `check_all_cpu_dscr_defaults`, `dscr_sysfs`, and `main`; scans `/sys/devices/system/cpu/` entries.

## Control Flow
The test writes default DSCR values, iterates CPU sysfs nodes, reads each default file, compares values, and restores original state on failure or completion.

## Dependencies
Depends on `dscr.h`, directory scanning, sysfs CPU topology, and default DSCR files.

## Integration Points
Covers sysfs ABI propagation from the global DSCR default to CPU-specific views.

## Risks
CPU hotplug or missing per-CPU files can cause transient failures. Writes mutate global DSCR defaults.

## Test/Build Signals
Pass is harness success after all CPU files match. Failures identify the specific file/value mismatch or sysfs access error.
