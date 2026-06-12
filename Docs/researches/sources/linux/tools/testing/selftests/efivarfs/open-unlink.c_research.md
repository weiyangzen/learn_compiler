# Research: sources/linux/tools/testing/selftests/efivarfs/open-unlink.c

## Purpose
Helper program verifying that an unlinked efivarfs variable cannot continue to be read through an already-open fd.

## Important APIs/Data Structures
`FS_IOC_GETFLAGS`, `FS_IOC_SETFLAGS`, `FS_IMMUTABLE_FL`, `open`, `write`, `unlink`, and `read`.

## Control Flow
The program creates a variable with standard EFI attributes and one data byte, clears immutable if present, reopens it read-only, unlinks the path, then attempts to read from the still-open fd. It succeeds only if the read returns no positive data.

## Dependencies
Requires efivarfs variable path, ioctl flag support, and permission to clear immutable bits and unlink the variable.

## Integration Points
Called by `efivarfs.sh` in `test_open_unlink`.

## Risks
Assumes little-endian unaligned write of `uint32_t` attributes into a char buffer is acceptable on the test architecture. Cleanup depends on the unlink succeeding.

## Test/Build Signals
Exit zero means read-after-unlink was blocked or EOF-like; nonzero reports the failed syscall or unexpected positive read.
