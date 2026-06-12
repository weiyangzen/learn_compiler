# Research: sources/linux/tools/testing/selftests/exec/non-regular.c

## Purpose
Confirms exec attempts on non-regular file types fail with expected errno values.

## Important APIs/Data Structures
Kselftest fixtures/variants, `symlink`, `mkdir`, `mknod`, `mkfifo`, `execv`, `fexecve`, and Unix sockets.

## Control Flow
Fixture variants create a symlink, directory, block device, char device, and fifo named after the file type. Each variant calls `execv` and checks the expected errno (`ELOOP` for symlink, `EACCES` for others). A separate socket fixture calls `fexecve` on a socket fd and expects `EACCES`.

## Dependencies
Requires root for block/char `mknod` variants, a usable `/bin/true` or `/usr/bin/true` target for symlink setup, and kselftest harness.

## Integration Points
Exec subsystem test for VFS file-type rejection behavior.

## Risks
Device-node tests skip only when `mknod` gets `EPERM`; other restricted-environment errors fail. Calling `execv` in the test process is safe only because it is expected to fail.

## Test/Build Signals
Kselftest harness output per fixture variant; unexpected successful exec would replace the process and be a severe failure.
