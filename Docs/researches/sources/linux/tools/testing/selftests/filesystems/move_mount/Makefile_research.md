# Research: sources/linux/tools/testing/selftests/filesystems/move_mount/Makefile

## Purpose
This Makefile builds the `move_mount_test` selftest for `MOVE_MOUNT_BENEATH`.

## Important APIs/Data Structures
It declares `TEST_GEN_PROGS := move_mount_test`, uses kernel/tools include flags, and links with libcap.

## Control Flow
`../../lib.mk` supplies standard selftest targets. The generated binary links in `../utils.c`.

## Dependencies
It depends on libcap, local namespace helpers, mount syscall wrappers, and current kernel headers.

## Integration Points
The produced test validates move-mount behavior alongside statmount-based mount id checks.

## Risks
Runtime depends on new `MOVE_MOUNT_BENEATH` kernel support and namespace privileges, which are not enforced at build time.

## Test/Build Signals
Successful build creates `move_mount_test`; test results are emitted by the kselftest harness.
