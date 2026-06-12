# Research: sources/linux/tools/testing/selftests/powerpc/scripts/hmi.sh

## Purpose
Shell driver for injecting and observing a PowerPC hypervisor maintenance interrupt test path. This file has 82 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Shell control variables and command probes drive the test; notable variables include `expected_hmis`.

## Control Flow
The script runs sequential shell probes, reads kernel state, performs the requested action, compares before/after observations, and exits with kselftest-style success, skip, or failure status.

## Dependencies
Explicit includes/imports: no explicit includes. No additional local dependencies beyond the selftest framework are visible in this file.

## Integration Points
Integrates with the PowerPC kselftest tree through local build rules and the common test harness.

## Risks
script results depend on live kernel configuration, permissions, and proc/sysfs/debugfs availability.

## Test/Build Signals
Exit status is the test signal, with output diagnostics identifying skipped prerequisites or changed kernel state.
