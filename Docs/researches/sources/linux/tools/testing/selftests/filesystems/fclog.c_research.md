# Research: sources/linux/tools/testing/selftests/filesystems/fclog.c

## Purpose
This selftest validates fscontext log read semantics for the new mount API, especially empty logs, consumed errors, persistence after `fsmount()`, and `EMSGSIZE` handling.

## Important APIs/Data Structures
The `ns` fixture stores the original mount namespace fd. Assertion macros normalize syscall results into negative errno values. Tests use `fsopen`, `fsconfig`, `fsmount`, `move_mount`, and reads from the fscontext fd.

## Control Flow
Fixture setup saves the host mount namespace, unshares a private mount namespace, and makes `/` private. Each test opens a tmpfs fscontext, optionally injects an invalid parameter, reads the log, and checks exact messages or errno. Teardown returns to the saved namespace.

## Dependencies
It depends on the mount API syscalls exposed by libc/kernel headers, tmpfs, mount namespaces, and `kselftest_harness.h`.

## Integration Points
The test exercises kernel fs_context logging that is shared by many filesystems and mount API users.

## Risks
The exact log string is asserted, so harmless wording changes in tmpfs error messages can fail the test. Namespace setup requires sufficient privileges.

## Test/Build Signals
Passing output includes four kselftest cases. Failures indicate incorrect errno, log consumption, or log persistence behavior.
