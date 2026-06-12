# Research: sources/linux/include/linux/mnt_namespace.h

## Purpose
`mnt_namespace.h` declares the mount namespace lifetime and procfs-facing interfaces used by namespace and VFS code.

## Important APIs/Data Structures
It forward-declares `struct mnt_namespace`, `struct fs_struct`, `struct user_namespace`, and `struct ns_common`; exports `init_mnt_ns`; declares `copy_mnt_ns()`, `put_mnt_ns()`, `from_mnt_ns()`; defines a cleanup helper for `put_mnt_ns`; and exposes proc mount file operations for mounts, mountinfo, and mountstats.

## Control Flow
Namespace creation copies an existing mount namespace with flags, user namespace, and fs context. Callers release namespaces with `put_mnt_ns()` or the `DEFINE_FREE` cleanup wrapper. Procfs mount views use the exported file operation tables.

## Dependencies
It is kernel-only and depends on cleanup helpers and error-pointer helpers. Concrete namespace, fs, and file-operation definitions live in VFS and namespace implementation headers/source files.

## Integration Points
Used by `clone`/`unshare` namespace creation, mount namespace refcounting, `/proc/*/mounts`, `/proc/*/mountinfo`, and `/proc/*/mountstats`.

## Risks
Leaking mount namespace references pins entire mount trees. Error-pointer-aware cleanup is important because copy paths may return `ERR_PTR`. Proc operation declarations must stay aligned with namespace visibility and permission rules.

## Test/Build Signals
Build signals cover namespace and procfs configurations. Runtime signals include clone/unshare mount namespace tests, namespace teardown, and proc mount output correctness.
