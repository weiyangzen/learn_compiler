# Research: sources/linux/tools/testing/selftests/pidfd/pidfd_setattr_test.c

## Purpose
Verifies pidfs inode attributes remain constrained: pidfd files should reject ownership changes, mode changes, and execution attempts.

## Important APIs/Data Structures
Uses a `FIXTURE(pidfs_setattr)` that forks a child, opens a pidfd, and stores the pidfd. Test cases call `fchown`, `fchmod`, and execute-related operations through the pidfd path, expecting failures.

## Control Flow
Fixture setup creates a stable live child and pidfd. Each test attempts one attribute mutation or execution path and asserts the kernel rejects it. Teardown kills/reaps the child and closes descriptors.

## Dependencies
Depends on pidfd syscall wrappers, kselftest harness macros, Unix file attribute syscalls, process signals, wait, and pidfs kernel behavior.

## Integration Points
Covers pidfs VFS integration for pidfd file descriptors, especially that pidfds are not treated like mutable regular files.

## Risks
Expected errno values can change if kernel permission checks move layers. Tests must keep the child alive long enough for the pidfd inode to remain meaningful.

## Test/Build Signals
Harness pass lines indicate rejected operations matched expectations. Build signals come from pidfd and kselftest harness availability.
