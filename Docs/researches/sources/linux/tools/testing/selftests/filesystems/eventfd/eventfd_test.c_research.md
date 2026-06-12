# Research: sources/linux/tools/testing/selftests/filesystems/eventfd/eventfd_test.c

## Purpose
This file verifies eventfd userspace-visible semantics: fd flags, `/proc/self/fdinfo` reporting, write validation, read validation, and semaphore versus counter read behavior.

## Important APIs/Data Structures
`struct error` stores a deferred diagnostic code and message for fdinfo checks. `sys_eventfd2()` wraps `__NR_eventfd2`. `verify_fdinfo()` scans `/proc/self/fdinfo/<fd>` for expected prefixes such as `eventfd-semaphore:`.

## Control Flow
The kselftest tests create eventfd descriptors with combinations of `EFD_CLOEXEC`, `EFD_NONBLOCK`, and `EFD_SEMAPHORE`, then assert `fcntl()` state or fdinfo content. Read/write tests validate that buffers shorter than eight bytes and writes of `UINT64_MAX` fail with `EINVAL`; semaphore tests check repeated reads decrement by one while non-semaphore reads consume the whole counter.

## Dependencies
The test depends on eventfd, fcntl, `/proc/self/fdinfo`, pthread-linked kselftest infrastructure, and standard errno semantics.

## Integration Points
It is built as `eventfd_test` by the local Makefile and runs under `kselftest_harness.h`.

## Risks
Fdinfo format changes can break the semaphore assertion even if syscall behavior remains correct. Tests assume eventfd2 syscall availability and standard procfs visibility.

## Test/Build Signals
Passing tests show expected kselftest pass output for all `TEST()` cases. Failures usually identify the syscall, flag, errno, or fdinfo key that diverged.
