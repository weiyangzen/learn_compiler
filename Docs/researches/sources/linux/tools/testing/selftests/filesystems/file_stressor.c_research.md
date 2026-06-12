# Research: sources/linux/tools/testing/selftests/filesystems/file_stressor.c

## Purpose
This long-running stress test targets file reference handling under `SLAB_TYPESAFE_BY_RCU` by racing high-volume file creation/close activity against `/proc/<pid>/fd` directory iteration.

## Important APIs/Data Structures
The `file_stressor` fixture stores a detached tmpfs fd, process counts, opener/getdents child pids, and opened `/proc/<pid>/fd` directory fds. It wraps `fsopen`, `fsconfig`, `fsmount`, and `move_mount`.

## Control Flow
Setup creates a private mount namespace and mounts detached tmpfs at `/slab_typesafe_by_rcu`. The test forks one opener and one getdents process per online CPU. Openers repeatedly create many files and close all fds; getdents workers repeatedly call `SYS_getdents64` on opener fd directories. After 15 minutes the parent kills workers. Teardown waits for killed children and removes the mountpoint.

## Dependencies
It depends on mount namespaces, tmpfs, procfs fd directories, `close_range`, `SYS_getdents64`, signals, and kselftest timeout support.

## Integration Points
The test stresses VFS file lifetime code indirectly through procfs iteration over another task's fd table.

## Risks
Runtime is intentionally long and resource intensive. The teardown assertion uses child wait status expectations that are sensitive to signal-exit interpretation.

## Test/Build Signals
The test uses `TEST_F_TIMEOUT(..., 900 * 2)` and sleeps for 900 seconds, so a normal pass is absence of warnings/failures during sustained load.
