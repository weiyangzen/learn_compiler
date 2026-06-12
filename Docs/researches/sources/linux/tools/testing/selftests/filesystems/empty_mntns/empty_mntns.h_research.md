# Research: sources/linux/tools/testing/selftests/filesystems/empty_mntns/empty_mntns.h

## Purpose
Shared constants and helper for empty mount namespace tests.

## Important APIs/Data Structures
Defines fallback `UNSHARE_EMPTY_MNTNS`, `CLONE_EMPTY_MNTNS`, includes `statmount.h`, and provides `count_mounts()` using `listmount(LSMT_ROOT, ...)` into a fixed 4096-entry array.

## Control Flow
Consumers include the header, call `count_mounts()`, and compare the returned mount count with expected empty-namespace values.

## Dependencies
Requires the local statmount/listmount wrapper header and kernel support for `listmount` at runtime.

## Integration Points
Used by `empty_mntns_test.c`, `clone3_empty_mntns_test.c`, and `overmount_chroot_test.c`.

## Risks
The fixed array caps counted mounts at 4096. Fallback flag values must match kernel UAPI; if upstream values changed, tests would be misleading.

## Test/Build Signals
No standalone build/run signal; compile errors catch missing wrapper types and runtime callers inspect negative returns.
