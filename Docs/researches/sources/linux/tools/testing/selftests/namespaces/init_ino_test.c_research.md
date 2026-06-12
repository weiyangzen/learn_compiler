# Research: sources/linux/tools/testing/selftests/namespaces/init_ino_test.c

## Purpose
This test verifies that namespace proc entries for PID 1 have the expected initial namespace inode constants defined by `<linux/nsfs.h>`. It covers ipc, uts, user, pid, cgroup, time, net, and mount namespaces.

## Important APIs/Data Structures
`struct ns_info` maps a human-readable namespace name to a `/proc/1/ns/...` path and an expected inode constant such as `IPC_NS_INIT_INO`, `USER_NS_INIT_INO`, or `NET_NS_INIT_INO`. The only syscall-level API used is `stat()` on each proc namespace path.

## Control Flow
`init_namespace_inodes` loops over the static `namespaces[]` table, stats each path, skips that namespace when the path is absent with `ENOENT`, and asserts that `st.st_ino` matches the expected constant. It emits a kselftest message for each match.

## Dependencies
The test depends on procfs, the presence of `/proc/1/ns`, and kernel UAPI constants in `<linux/nsfs.h>`. It also uses the kselftest harness for assertions and skip reporting.

## Integration Points
This is a low-level invariant test for nsfs inode numbering. Other namespace tests compare namespace inode identity dynamically; this file specifically checks that the init namespace constants exported in headers match runtime procfs state.

## Risks
Containers or restricted procfs configurations may make `/proc/1/ns/...` reflect the container's PID 1 rather than the host init process. Older kernels may lack newer namespace paths such as time namespaces, which the test explicitly treats as skippable.

## Test/Build Signals
Passing output reports each available namespace inode matching its expected constant. Skips for unavailable namespaces are acceptable. Any mismatch means the UAPI constant and runtime nsfs inode assignment disagree for that namespace type.
