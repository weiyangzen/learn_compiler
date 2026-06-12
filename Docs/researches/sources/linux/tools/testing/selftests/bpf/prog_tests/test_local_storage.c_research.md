# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_local_storage.c

## Purpose
This test validates task, inode, and socket local storage behavior from both syscall map operations and LSM-triggered runtime paths.

## Important APIs/data structures
`struct storage` mirrors local storage values with an object pointer and integer value. `check_syscall_operations()` exercises lookup, create, lookup, delete, and missing lookup on a local-storage map. `run_self_unlink()` forks a copied `rm` binary that attempts to unlink itself while the BPF LSM program monitors the child PID.

## Control flow
`test_test_local_storage()` loads and attaches the `local_storage` skeleton, opens a pidfd for the current process, validates task storage operations, creates a temp directory and copied `/bin/rm`, validates inode storage operations on that file, runs the self-unlink denial scenario, performs a rename that exercises a null-inode path, starts an IPv6 server socket, validates socket storage operations, then removes the temp directory and closes descriptors.

## Dependencies
Dependencies include `local_storage.skel.h`, `network_helpers.h`, `task_local_storage_helpers.h`, pidfd support through `sys_pidfd_open`, `/bin/rm`, shell `cp/mv/rm`, and LSM hook availability.

## Integration points
It ties BPF local-storage maps to process, inode, and socket objects and uses skeleton data/BSS fields to verify LSM hook-side results.

## Risks
Temporary executable manipulation and shell cleanup are environment dependent. LSM program attach failures or unavailable pidfd support prevent meaningful coverage.

## Test/build signals
Pass requires successful map syscall operation sequences, `EPERM` from self-unlink, zero `inode_storage_result`, zero `sk_storage_result`, and clean skeleton destruction.
