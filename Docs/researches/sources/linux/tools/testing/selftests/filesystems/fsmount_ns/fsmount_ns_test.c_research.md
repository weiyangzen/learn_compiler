# Research: sources/linux/tools/testing/selftests/filesystems/fsmount_ns/fsmount_ns_test.c

## Purpose
This file tests `fsmount()` with `FSMOUNT_NAMESPACE`, where a configured filesystem can be materialized as a mount fd associated with a new mount namespace.

## Important APIs/Data Structures
Helpers include `get_mnt_ns_id()`, `get_mnt_ns_id_from_path()`, `create_tmpfs_fd()`, `dump_mounts()`, and `log_mount()`. Fixtures cover normal variants, capability dropping, user namespace behavior, and mount attribute propagation. It uses `statmount.h`, `wrappers.h`, and `utils.h`.

## Control Flow
The main fixture creates tmpfs fscontext fds and calls `sys_fsmount()` with variants such as `FSMOUNT_NAMESPACE`, `FSMOUNT_CLOEXEC`, or both. Tests compare namespace ids, call `listmount()` and `statmount()`, fork children to try `setns()`, and validate tmpfs type. Later fixtures verify `CAP_SYS_ADMIN` requirements, operation inside user namespaces, `umount2()` behavior for namespace-created mounts, and attr flags like read-only/noexec/nosuid/noatime.

## Dependencies
It depends on new mount API syscalls, `NS_GET_MNTNS_ID`, `statmount/listmount`, user namespaces, libcap-backed helpers, tmpfs, and kselftest harness macros.

## Integration Points
The test is built with `../utils.c` and shares syscall wrappers with other mount namespace selftests. It validates kernel API behavior consumed by detached mount and namespace management tools.

## Risks
The source contains duplicated statement fragments in a few paths, which is a source-maintenance risk if compiled as-is. Behavior is highly dependent on kernel feature availability and namespace permissions.

## Test/Build Signals
Unsupported syscalls are converted to skips. Passing tests demonstrate namespace creation, introspection, setns behavior, capability enforcement, and attr preservation.
