# Research: sources/linux/tools/testing/selftests/powerpc/security/mitigation-patching.sh

## Purpose
Shell test that checks mitigation patching does not unexpectedly taint the running kernel. This file has 78 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Shell control variables and command probes drive the test; notable variables include `TIMEOUT`, `rc`, `tainted`, `mitigations`, `orig_tainted`, `tainted`.

## Control Flow
The script runs sequential shell probes, reads kernel state, performs the requested action, compares before/after observations, and exits with kselftest-style success, skip, or failure status.

## Dependencies
Explicit includes/imports: no explicit includes. Additional dependencies: perf counters, cache-line assumptions, mitigation sysfs/debugfs state, and PowerPC SPR access.

## Integration Points
Integrates with security mitigation selftests, perf-event measurement helpers, branch/cache assembly loops, and kernel mitigation controls exposed through sysfs or debugfs.

## Risks
script results depend on live kernel configuration, permissions, and proc/sysfs/debugfs availability.

## Test/Build Signals
Exit status is the test signal, with output diagnostics identifying skipped prerequisites or changed kernel state.
