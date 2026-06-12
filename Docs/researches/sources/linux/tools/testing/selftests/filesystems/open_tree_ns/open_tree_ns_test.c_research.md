# Research: sources/linux/tools/testing/selftests/filesystems/open_tree_ns/open_tree_ns_test.c

## Purpose
This file tests `open_tree()` with `OPEN_TREE_NAMESPACE`, which creates a detached mount tree represented as a new mount namespace.

## Important APIs/Data Structures
Helpers mirror the fsmount namespace test: `get_mnt_ns_id()`, `get_mnt_ns_id_from_path()`, `log_mount()`, and `dump_mounts()`. Fixtures cover normal variants, capability checks, user namespace behavior, and unbindable mount handling.

## Control Flow
Variant tests call `sys_open_tree()` on `/`, `/tmp`, `/proc`, or `/run` with `OPEN_TREE_NAMESPACE`, `AT_RECURSIVE`, and `OPEN_TREE_CLOEXEC`, then inspect the returned fd's namespace id and mount list. Other tests fork children for `setns()`, check `CAP_SYS_ADMIN`, run inside user namespaces, validate recursive behavior, test umount failure/success scenarios, and verify unbindable mounts either fail directly or are skipped recursively.

## Dependencies
It depends on `open_tree`, `NS_GET_MNTNS_ID`, `statmount/listmount`, mount/user namespaces, tmpfs, `utils.h`, and libcap.

## Integration Points
It shares utility and statmount infrastructure with fsmount namespace tests and validates another entry point into namespace-producing detached mount trees.

## Risks
The source contains duplicated fragments/braces in a few locations, which is a compile-maintenance risk. Runtime behavior depends on very new kernel flags and namespace permissions.

## Test/Build Signals
Unsupported `OPEN_TREE_NAMESPACE` paths are skipped on `EINVAL`. Passing cases prove namespace ids, mount counts, setns, capability gates, and unbindable semantics.
