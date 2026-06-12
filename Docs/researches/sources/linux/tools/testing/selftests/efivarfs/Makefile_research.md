# Research: sources/linux/tools/testing/selftests/efivarfs/Makefile

## Purpose
Build metadata for efivarfs selftests.

## Important APIs/Data Structures
Sets `CFLAGS = -Wall`, builds `open-unlink` and `create-read`, runs `efivarfs.sh`, and includes `../lib.mk`.

## Control Flow
Kselftest compiles the two C helper binaries and stages the shell test that invokes them.

## Dependencies
Requires a C compiler, libc headers, and kselftest `lib.mk`.

## Integration Points
Registers efivarfs shell and helper tests in the filesystem-related selftest suite.

## Risks
The Makefile does not encode runtime root/EFI prerequisites; those are checked by the shell script.

## Test/Build Signals
Successful build produces `open-unlink` and `create-read`; runtime status comes from `efivarfs.sh`.
