# Research: sources/linux/tools/testing/selftests/mount_setattr/mount_setattr_test.c

## Purpose
`mount_setattr_test.c` is a comprehensive kselftest for `mount_setattr()`, `open_tree_attr()`, idmapped mounts, `MOUNT_ATTR_NOSYMFOLLOW`, recursive mount attribute updates, propagation changes, detached mount trees, and related failure cases.

## Important APIs/Data Structures
- Defines syscall wrappers `sys_mount_setattr()` and `sys_open_tree_attr()`.
- Uses `struct mount_attr` for attribute set/clear, propagation, and idmap namespace fd.
- Provides namespace helpers, mountinfo parsing helpers, `read_mnt_flags()`, and a pthread worker for concurrent attribute changes.
- Uses two fixtures: `mount_setattr` for general attribute/detached tree tests and `mount_setattr_idmapped` for idmapped mount tests.
- Uses wrappers from `../filesystems/wrappers.h` for new mount API calls such as `fsopen`, `fsconfig`, `fsmount`, `open_tree`, and `move_mount`.

## Control Flow
- Fixture setup creates private user and mount namespaces, mounts tmpfs/ramfs/devpts trees under `/mnt` and `/tmp`, and prepares a symlink for nosymfollow checks.
- General tests validate invalid attributes, extensible struct sizing, basic and recursive flag changes, writer failure rollback, mixed options, atime transitions, multithreaded calls, wrong namespace errors, and `MOUNT_ATTR_NOSYMFOLLOW`.
- Idmapped fixture setup creates tmpfs trees and an ext4 loop image, then tests invalid namespace fds, initial user namespace rejection, attached versus detached mount idmap rules, idmap immutability, and invalid recursive idmap trees.
- Detached tree tests exercise `open_tree()` clones, anonymous mount namespace ownership, moving detached trees onto detached or attached targets, close semantics, propagation isolation, and mount root `statx()` attributes.

## Dependencies
- Requires user namespaces, mount namespaces, tmpfs, ramfs, devpts, loop ext4 support, `mkfs.ext4`, pthreads, and current mount API syscalls.
- Uses `/proc/self/mountinfo`, uid/gid maps, `/mnt`, and `/tmp`.
- Requires kernel support for `mount_setattr`; otherwise tests skip through harness `SKIP`.

## Integration Points
- Built by `mount_setattr/Makefile` as a kselftest harness binary.
- Closely tests VFS mount API behavior exposed to userspace and wrapper helpers shared with filesystem selftests.

## Risks
- Large fixture setup changes global-looking paths but relies on private mount namespaces; setup failures can cascade across many tests.
- Idmapped tests depend on ext4 loop setup and external `mkfs.ext4`.
- Some tests intentionally rely on exact errno values such as `EINVAL`, `EPERM`, and `ELOOP`.
- Concurrency test coverage is limited to a small default thread count capped by CPU count.

## Test/Build Signals
- Uses `TEST_HARNESS_MAIN`; each `TEST_F` reports through kselftest harness.
- Unsupported syscall results in skipped tests.
- Failures include assertion line context from `kselftest_harness`.
