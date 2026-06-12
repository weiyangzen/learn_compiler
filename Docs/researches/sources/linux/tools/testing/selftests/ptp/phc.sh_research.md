# Research: sources/linux/tools/testing/selftests/ptp/phc.sh

## Purpose
Shell kselftest for PTP hardware clock control using `phc_ctl`, covering settime, adjtime, and adjfreq operations with cleanup.

## Important APIs/Data Structures
Important shell entry points/functions: `require_command`, `phc_sanity`, `check_err`, `log_test`, `tests_run`, `settime_do`, `adjtime_do`, `adjfreq_do`, `cleanup`, `settime`, `adjtime`, `adjfreq`. External commands observed: `awk`, `grep`, `phc_ctl`, `echo`, `wait`.

## Control Flow
The script initializes environment and temporary/result paths, validates arguments or prerequisites, then runs shell commands in sequence with traps or helper functions for cleanup and status propagation.

## Dependencies
PTP hardware clock device/tooling.

## Integration Points
Integrated into `tools/testing/selftests/ptp`, combining the `testptp` utility with shell-level PHC validation.

## Risks
unsupported features or missing privileges may produce kselftest skip paths.

## Test/Build Signals
Runtime signal is the script exit code: 0 for success, nonzero for failure, and 4 where the script follows kselftest skip conventions. Shell output/log files provide detailed diagnostics.
