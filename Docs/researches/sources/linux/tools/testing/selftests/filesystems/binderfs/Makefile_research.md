# Research: sources/linux/tools/testing/selftests/filesystems/binderfs/Makefile

## Purpose
Build metadata for binderfs filesystem selftests.

## Important APIs/Data Structures
Adds kernel header includes and `-pthread`, sets `TEST_GEN_PROGS := binderfs_test`, and includes `../../lib.mk`.

## Control Flow
Compiles `binderfs_test.c` into a pthread-linked kselftest binary.

## Dependencies
Requires Android binder and binderfs UAPI headers, pthreads, and kselftest infrastructure.

## Integration Points
Registers binderfs tests under filesystem selftests.

## Risks
Runtime requires kernel binderfs support and often root or user namespace support; build success alone is not meaningful.

## Test/Build Signals
Successful build yields `binderfs_test`; runtime harness handles skip/pass/fail.
