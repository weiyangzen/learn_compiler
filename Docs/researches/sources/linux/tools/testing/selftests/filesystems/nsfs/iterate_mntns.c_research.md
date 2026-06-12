# Research: sources/linux/tools/testing/selftests/filesystems/nsfs/iterate_mntns.c

## Purpose
This kselftest validates nsfs mount namespace iteration ioctls for moving forward and backward through known mount namespaces.

## Important APIs/Data Structures
`struct mnt_ns_info` carries `size`, `nr_mounts`, and `mnt_ns_id`. The fixture stores eleven mount namespace fds and ids. Ioctls under test are `NS_MNT_GET_INFO`, `NS_MNT_GET_NEXT`, and `NS_MNT_GET_PREV`.

## Control Flow
Fixture setup repeatedly unshares a mount namespace, opens `/proc/self/ns/mnt`, and records each namespace id. Tests iterate from first to last and last to first, count seen known ids, step through known sequences after `setns()`, and verify unrelated autofs ioctls fail with `ENOTTY`.

## Dependencies
It depends on mount namespace creation, nsfs ioctl support, autofs ioctl constants, and the kselftest harness.

## Integration Points
It exercises `/proc/self/ns/mnt` descriptors and validates the kernel nsfs iterator API visible to namespace-management tools.

## Risks
Namespace ordering assumptions are tied to kernel iterator semantics. The test closes fds while iterating, so ownership of duplicated versus fixture fds must remain clear.

## Test/Build Signals
Passing output covers forward/backward full iteration, directional stepping, and invalid ioctl rejection.
