# Research: sources/linux/tools/testing/selftests/pstore/pstore_crash_test

## Purpose
Destructive pstore helper that prepares sysrq/panic settings, records UUID state, creates a reboot flag, and intentionally crashes the kernel through `/proc/sysrq-trigger`.

## Important APIs/Data Structures
Important shell entry points/functions: none visible in this file. External commands observed: `echo`.

## Control Flow
The script initializes environment and temporary/result paths, validates arguments or prerequisites, then runs shell commands in sequence with traps or helper functions for cleanup and status propagation.

## Dependencies
procfs runtime files, pstore backend, sysrq, and reboot state.

## Integration Points
Integrated into the pstore selftest workflow split across pre-crash, crash, and post-reboot phases, with `common_tests` providing shared state and logs.

## Risks
pstore crash flows are destructive and intentionally reboot or crash the system.

## Test/Build Signals
Runtime signal is the script exit code: 0 for success, nonzero for failure, and 4 where the script follows kselftest skip conventions. Shell output/log files provide detailed diagnostics.
