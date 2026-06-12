# Research: sources/linux/tools/testing/selftests/sysctl/sysctl.sh

## Purpose
`sysctl.sh` is a root-only kselftest shell harness for the proc sysctl interface and the `test_sysctl` kernel module. It exercises numeric, string, array, bitmap, boot-parameter, registration, mount-point, empty-directory, and u8 range-check behavior.

## Important APIs/Data Structures
The script uses `ALL_TESTS` entries with fields `TEST_ID:TEST_COUNT:ENABLED:TARGET:SKIP_NO_TARGET`. Key functions include `test_reqs()`, `allow_user_defaults()`, `check_production_sysctl_writes_strict()`, `load_req_mod()`, `reset_vals()`, verification helpers, `run_numerictests()`, `run_wideint_tests()`, digit-limit tests, type-specific test functions `sysctl_test_0001` through `sysctl_test_0012`, and argument dispatch in `parse_args()`.

## Control Flow
Startup checks root and required tools, sets default paths, forces or verifies `kernel/sysctl_writes_strict`, loads `test_sysctl` if needed, installs an EXIT trap for cleanup, then runs all tests or a selected mode. Each test resolves its target from `ALL_TESTS`, optionally skips missing targets, runs its helper loops, and aborts immediately on failure via `test_rc()`.

## Dependencies
It depends on bash, root privileges, `perl`, `getconf`, `diff`, `modprobe`, `dd`, `grep`, `dmesg`, `/proc/sys`, `/sys/module/test_sysctl`, and a kernel built with `CONFIG_TEST_SYSCTL` as module or built-in.

## Integration Points
The sysctl Makefile registers this script as the only test program. The script manipulates `/proc/sys/debug/test_sysctl` nodes created by the test module and restores original target values plus the original strict-write setting on exit.

## Risks
The script writes to production `kernel/sysctl_writes_strict`, restoring it only through the EXIT trap. It aborts on first error, so later tests may not run. Bitmap tests use random data, which broadens coverage but can make failures harder to reproduce. Some variable expansions are unquoted and assume simple paths/values.

## Test/Build Signals
Pass output is a sequence of `OK` lines for each selected test. Skip code is `4` for missing root/tools/module/boot preconditions. Failures print `FAIL` and exit with the failing return code.
