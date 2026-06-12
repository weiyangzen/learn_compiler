# Research: sources/linux/tools/testing/selftests/pstore/common_tests

## Purpose
Shared shell library for pstore selftests, setting up logging, UUID state, backend detection, and helper routines used before and after crash/reboot tests.

## Important APIs/Data Structures
Important shell entry points/functions: `errexit`, `absdir`, `show_result`, `check_files_exist`, `operate_files`, `prlog`. External commands observed: `make`, `cat`, `echo`.

## Control Flow
The script initializes environment and temporary/result paths, validates arguments or prerequisites, then runs shell commands in sequence with traps or helper functions for cleanup and status propagation.

## Dependencies
procfs runtime files, pstore backend, sysrq, and reboot state.

## Integration Points
Integrated into the pstore selftest workflow split across pre-crash, crash, and post-reboot phases, with `common_tests` providing shared state and logs.

## Risks
main risk is drift between the test assumptions and the kernel ABI or local tooling environment.

## Test/Build Signals
Runtime signal is the script exit code: 0 for success, nonzero for failure, and 4 where the script follows kselftest skip conventions. Shell output/log files provide detailed diagnostics.

## Additional Source Signals
- Embedded make/test variables observed: TEST_STRING_PATTERN
