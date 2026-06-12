# Research: sources/linux/tools/testing/selftests/pidfd/pidfd_xattr_test.c

## Purpose
Verifies extended attribute behavior on pidfs pidfd inodes, including set/get/list operations and persistence across child lifecycle changes.

## Important APIs/Data Structures
Uses `FIXTURE(pidfs_xattr)` with pid and pidfd, and tests `setxattr`, `getxattr`, `listxattr`, `removexattr`, pidfd path handling, and kselftest harness assertions.

## Control Flow
Setup forks a child and opens a pidfd. One test writes multiple xattrs, reads them back, validates list contents, and removes them. Another verifies whether attributes remain visible as expected after process exit/reap transitions.

## Dependencies
Depends on pidfs xattr support, pidfd wrappers, sys/xattr APIs, process signaling/waiting, and kselftest harness macros.

## Integration Points
Covers pidfs VFS metadata integration for userspace that may attach bookkeeping to pidfd-backed files.

## Risks
xattr namespace support can vary by filesystem and kernel configuration. Lifecycle expectations are subtle because pidfs inodes are tied to pidfd references and task lifetime.

## Test/Build Signals
Pass signals are harness successes for each xattr operation. Failures indicate missing xattr support, incorrect persistence, bad list formatting, or unexpected errno values.
