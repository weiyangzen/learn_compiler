# Research: sources/linux/tools/testing/selftests/move_mount_set_group/Makefile

## Purpose
This Makefile builds the `move_mount_set_group_test` kselftest binary.

## Important APIs/Data Structures
- Sets `CFLAGS = -g $(KHDR_INCLUDES) -Wall -O2`.
- Declares `TEST_GEN_FILES += move_mount_set_group_test`.
- Includes `../lib.mk`.

## Control Flow
- The common kselftest make logic compiles the C test into a generated file.

## Dependencies
- Requires kernel headers exposing move_mount constants or compatible local fallbacks in the C file.
- Runtime requires namespace and mount syscall support.

## Integration Points
- Adds the move-mount set-group test to the kselftest generated-file inventory.

## Risks
- Build success does not imply runtime support for `MOVE_MOUNT_SET_GROUP`; the binary probes that itself.

## Test/Build Signals
- Successful build yields `move_mount_set_group_test`.
- Runtime reporting is via `kselftest_harness`.
