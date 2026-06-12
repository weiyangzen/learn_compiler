# Research: sources/linux/tools/testing/selftests/pidfd/pidfd_file_handle_test.c

## Purpose
Tests pidfs export-file-handle behavior through `name_to_handle_at()` and `open_by_handle_at()` for live, exited, reaped, same-namespace, child-namespace, and foreign-namespace pidfds.

## Important APIs/Data Structures
Uses fixture `file_handle` with self pidfd and three child pidfds. Important calls include `create_child()`, `name_to_handle_at()`, `open_by_handle_at()`, `setns()`, `fstat()`, `sys_waitid()`, and `sys_pidfd_send_signal()`. Also defines fallbacks for `AT_HANDLE_CONNECTABLE` and `AT_HANDLE_FID`.

## Control Flow
Fixture setup opens a pidfd for self and creates three paused children in user and PID namespaces, synchronizing with socketpairs. Tests obtain file handles from pidfds, reopen them through a pidfd or `FD_PIDFS_ROOT`, compare device/inode identity, validate namespace restrictions, verify behavior for exited-but-not-reaped versus reaped tasks, check valid and invalid open flags, reject lookup attempts, and check handle flag semantics.

## Dependencies
Depends on pidfs export operations, pidfds, user and PID namespaces, `open_by_handle_at`, `name_to_handle_at`, socketpairs, signals, and kselftest harness macros.

## Integration Points
Exercises pidfs as a filesystem object that can export and decode handles while respecting PID namespace hierarchy.

## Risks
Requires relatively new pidfs functionality and namespace permissions. The fixture creates paused children and must kill/reap them in teardown. Some tests intentionally call `setns()`, changing namespace context for the test process path.

## Test/Build Signals
Passes confirm reopened pidfds match original stat identity and invalid namespace, lifecycle, lookup, and flag cases fail with expected behavior.
