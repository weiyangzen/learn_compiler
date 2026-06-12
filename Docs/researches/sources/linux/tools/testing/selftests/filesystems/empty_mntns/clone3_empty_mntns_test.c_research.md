# Research: sources/linux/tools/testing/selftests/filesystems/empty_mntns/clone3_empty_mntns_test.c

## Purpose
Tests `clone3()` creation of empty mount namespaces through `CLONE_EMPTY_MNTNS` and interactions with other clone flags.

## Important APIs/Data Structures
`sys_clone3`, `struct __clone_args`, `CLONE_EMPTY_MNTNS`, `CLONE_NEWNS`, `CLONE_NEWUSER`, `CLONE_NEWPID`, `CLONE_PIDFD`, `CLONE_FS`, `listmount`, `statmount`, `fsopen/fsmount`, `enter_userns`, and kselftest fixtures.

## Control Flow
A support probe forks into a user namespace and tries clone3 with the flag. Tests then verify the child has exactly one mount with root equal to cwd, the flag implies `CLONE_NEWNS`, combinations with user/UTS/IPC/PID namespaces work, `CLONE_FS` fails with `EINVAL`, `CLONE_PIDFD` returns a pidfd, lack of caps yields `EPERM`, the parent namespace is unchanged, many parent mounts collapse to one child mount, statmount reports nullfs root properties, listmount returns one entry, and tmpfs can be mounted over the nullfs root using the new mount API.

## Dependencies
Requires clone3, empty mount namespace kernel support, user namespace capability setup, listmount/statmount syscalls, and mount API wrappers.

## Integration Points
Complements `empty_mntns_test.c` by covering the clone/fork path rather than unshare.

## Risks
New UAPI availability varies widely; unsupported kernels skip via fixture setup. Many tests encode child failure reasons as numeric `_exit` values, requiring source inspection to decode.

## Test/Build Signals
Kselftest harness reports each clone3 variant; unsupported feature is skipped in fixture setup.
