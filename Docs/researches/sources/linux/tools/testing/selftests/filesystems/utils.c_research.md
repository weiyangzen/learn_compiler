# Research: sources/linux/tools/testing/selftests/filesystems/utils.c

## Purpose
Provides shared filesystem selftest helpers for user namespace creation, id mapping, credential switching, capability dropping, simple file writes, PID waiting, and unique mount ID lookup.

## Important APIs/Data Structures
Defines local `struct id_map`, intrusive `struct list`, and `struct userns_hierarchy`. Exports `get_userns_fd()`, `switch_ids()`, `setup_userns()`, `enter_userns()`, `caps_down()`, `cap_down()`, `wait_for_pid()`, `write_file()`, and `get_unique_mnt_id()`.

## Control Flow
Namespace helpers clone helper children, write `/proc/<pid>/{u,g}id_map`, synchronize through socketpairs, open namespace file descriptors, and reap children. Setup helpers unshare namespaces, install uid/gid maps, and make the mount tree private.

## Dependencies
Uses Linux namespace, mount, capability, xattr, statx, eventfd/socket, and kselftest headers, plus local `wrappers.h` and `utils.h`.

## Integration Points
Shared by filesystem selftests that need idmapped mounts, unprivileged user namespaces, or capability state changes before exercising VFS behavior.

## Risks
Privilege-sensitive code depends on `/proc` map write ordering, `setgroups` denial, clone stack lifetime, and capability APIs. Failures may be environment dependent when user namespaces or capabilities are restricted.

## Test/Build Signals
Build requires kernel headers and libcap declarations. Runtime signals are kselftest messages, negative errno-style helper returns, and zero/nonzero setup results.
