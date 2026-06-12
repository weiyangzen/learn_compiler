# Research: sources/linux/tools/testing/selftests/move_mount_set_group/move_mount_set_group_test.c

## Purpose
`move_mount_set_group_test.c` validates `move_mount(MOVE_MOUNT_SET_GROUP)`, especially copying shared mount group state between mount trees from nested mount namespaces.

## Important APIs/Data Structures
- Provides fallbacks for `CLONE_NEWNS`, `CLONE_NEWUSER`, `MS_SHARED`, `MS_PRIVATE`, `MOVE_MOUNT_SET_GROUP`, and empty-path flags.
- Helper `is_shared_mount()` parses `/proc/self/mountinfo`.
- `move_mount_set_group_supported()` performs a live tmpfs/bind/shared mount probe.
- `struct child_args` transfers namespace fds and mount fd from clone children.

## Control Flow
- Fixture setup enters an unprivileged user and mount namespace, probes support, mounts private tmpfs at `/tmp`, and creates a tmpfs mount at `/tmp/A`.
- The test creates one child namespace where `/tmp/A` is shared and another where it is not, then calls `move_mount()` with `MOVE_MOUNT_SET_GROUP` and empty-path source/target fds.
- It switches into the target child mount namespace and verifies `/tmp/A` became shared.

## Dependencies
- Requires user namespaces, mount namespaces, tmpfs, `move_mount` syscall, `setns`, clone with shared VM/files for fd transfer, and `/proc/self/mountinfo`.
- Uses `kselftest_harness`.

## Integration Points
- Built by the move_mount_set_group Makefile as a standalone harness test.
- Exercises mount propagation semantics related to the newer move_mount flag.

## Risks
- Uses shared memory/file table clone flags to communicate fds; failure in child setup can leave invalid fd state.
- Support probe mutates `/tmp` in the private namespace and must detach it afterward.
- Exact propagation parsing depends on mountinfo optional field formatting.

## Test/Build Signals
- Unsupported `MOVE_MOUNT_SET_GROUP` is reported as an expected skip through `XFAIL`/`SKIP`.
- Success is the harness passing `complex_sharing_copying`.
