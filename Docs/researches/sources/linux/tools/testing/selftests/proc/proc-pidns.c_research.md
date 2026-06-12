# Research: sources/linux/tools/testing/selftests/proc/proc-pidns.c

## Purpose
Kselftest harness suite for procfs `pidns=` mount and fsconfig behavior, including namespace fd/string inputs and EBUSY reconfiguration checks.

## Important APIs/Data Structures
Important C entry points/helpers: `touch`, `ns, pidns_mount_string_path`, `ns, pidns_fsconfig_string_path`, `ns, pidns_fsconfig_fd`, `ns, pidns_reconfigure_remount`, `ns, pidns_reconfigure_fsconfig_string_path`, `ns, pidns_reconfigure_fsconfig_fd`, `ns`. Includes: `assert.h`, `errno.h`, `sched.h`, `stdbool.h`, `stdlib.h`, `string.h`, `unistd.h`, `stdio.h`, `sys/mount.h`, `sys/stat.h`; plus 2 more. Defines/constants: `ASSERT_ERRNO`, `ASSERT_ERRNO_EQ`, `ASSERT_SUCCESS`. Kernel/libc calls visible in source: `open`, `fork`, `unshare`, `mount`, `setns`, `prctl`, `waitpid`, `fsopen`, `fsconfig`, `fsmount`, `faccessat`.

## Control Flow
Control flow is organized by kselftest harness fixtures/tests: setup prepares kernel objects or process state, each TEST/TEST_F exercises one ABI path, and harness teardown or process exit reports the result.

## Dependencies
kselftest harness, Linux prctl API, procfs runtime files, namespace support and privileges, mount/new-mount API support.

## Integration Points
Integrated into the procfs selftest suite built by `tools/testing/selftests/proc/Makefile`, targeting procfs ABI and namespace-sensitive behavior.

## Risks
assert-based checks abort immediately and are intended for test binaries rather than graceful libraries; namespace and mount operations are privilege- and kernel-config-sensitive.

## Test/Build Signals
Build signal is successful compilation against `kselftest_harness.h`; runtime signal is harness PASS/FAIL/SKIP output and process exit status.
