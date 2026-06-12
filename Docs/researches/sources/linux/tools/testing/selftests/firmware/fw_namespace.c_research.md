# Research: sources/linux/tools/testing/selftests/firmware/fw_namespace.c

## Purpose
Checks that firmware loading resolves paths from the mount namespace of PID 1/parent context rather than the caller child namespace.

## Important APIs/Data Structures
Uses `mount`, `umount`, `unshare(CLONE_NEWNS)`, `fork`, `waitpid`, and sysfs trigger writes. Global `fw_path` tracks cleanup.

## Control Flow
Mounts tmpfs on `/lib/firmware`, writes a test firmware file, then forks children that alter mount namespace visibility before triggering firmware loads. It expects parent-namespace firmware to load and child-only firmware visibility to fail.

## Dependencies
Requires root-like mount privileges, `/lib/firmware` mountability, and a sysfs trigger path argument from the shell runner.

## Integration Points
Built by the firmware Makefile and invoked by `fw_run_tests.sh` before policy-matrix shell tests.

## Risks
Mutates `/lib/firmware` mount state and assumes cleanup can unmount it. Failures before cleanup can leave temporary mount changes.

## Test/Build Signals
Prints namespace test phases and exits success only if positive and negative namespace cases behave as expected.
