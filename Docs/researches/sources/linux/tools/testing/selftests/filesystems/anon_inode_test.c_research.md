# Research: sources/linux/tools/testing/selftests/filesystems/anon_inode_test.c

## Purpose
Verifies anon inode file descriptors from the new mount API reject ownership changes, chmod, exec, and reopening through procfs.

## Important APIs/Data Structures
`sys_fsopen("tmpfs", 0)`, `fchown`, `fchmod`, `execveat(AT_EMPTY_PATH)`, `dup2`, `open('/proc/self/fd/500')`, and kselftest harness.

## Control Flow
Each test opens a tmpfs filesystem context fd through `fsopen`. It expects `fchown` and `fchmod` to fail with `EOPNOTSUPP`, `execveat` on the fd to fail with `EACCES`, and opening a duplicated procfd path to fail with `ENXIO`.

## Dependencies
Requires new mount API syscall wrappers from `wrappers.h`, tmpfs support, and procfs for the reopen test.

## Integration Points
Filesystem/VFS selftest for anonymous inode operation restrictions.

## Risks
If `fsopen` is unavailable or blocked, setup assertions fail rather than skip. The `execveat` call must fail to avoid replacing the test process.

## Test/Build Signals
Kselftest harness reports four tests.
