# Research: sources/linux/tools/testing/selftests/namespaces/ns_active_ref_test.c

## Purpose
This file is the broad active-reference lifecycle suite for namespaces. It verifies that namespaces remain reopenable while an active reference exists, become inaccessible after all references disappear, and propagate active references correctly through user namespace ownership hierarchies.

## Important APIs/Data Structures
The suite uses `struct file_handle`, `struct nsfs_file_handle`, `FD_NSFS_ROOT`, and `FILEID_NSFS` to obtain or construct nsfs handles and reopen namespaces with `open_by_handle_at()`. It also uses `name_to_handle_at()`, `setns()`, `ioctl(NS_GET_ID)`, `ioctl(NS_GET_USERNS)`, `listns()` through `sys_listns()`, pthread helpers for thread-based lifecycle tests, and proc namespace descriptors such as `/proc/self/ns/net`.

## Control Flow
Early tests cover simple cases: init namespaces are always active, a child-created namespace becomes inactive after exit, another process or an open fd keeps a namespace active, and user/PID namespace lifecycles clean up after tasks exit. Later tests build parent-child user namespace hierarchies, bind mounts, multilevel trees, multiple children under one parent, mixed namespace types owned by one user namespace, deep propagation, and thread/subprocess combinations. The common pattern is to create namespaces in a child or thread, pass either IDs or file handles to the parent, hold or release references in a controlled order, and assert whether `open_by_handle_at()` succeeds or fails with `ENOENT`/`ESTALE`.

## Dependencies
The file depends on nsfs file handles, `FD_NSFS_ROOT`, user namespace setup helpers, mount operations for bind-mount cases, pthreads, procfs namespace paths, and the kselftest harness. Several tests require permissions for user, net, mount, and PID namespace creation.

## Integration Points
This file is a primary integration test for the kernel namespace active-reference model. It ties together nsfs handle export/reopen behavior, user namespace parent ownership, namespace descriptors, bind mounts, `listns()` visibility, and thread/task lifetime rules.

## Risks
The suite is large and stateful inside individual tests, with many children, pipes, mounts, and fds. Host restrictions on namespace creation or mounts can convert intended coverage into skips or setup failures. Tests that manually construct `struct nsfs_file_handle` rely on the kernel's expected handle layout. Race timing around child exit and thread termination can expose flaky behavior if synchronization is weakened.

## Test/Build Signals
Passing signals are reference-state transitions: handles reopen while fds/tasks/bind mounts/children keep namespaces active, and fail with `ENOENT` or `ESTALE` once references are gone. Parent namespace reopening while a child namespace is active is the key propagation signal. Build requires the shared filesystem utilities and pthread-capable toolchain support.
