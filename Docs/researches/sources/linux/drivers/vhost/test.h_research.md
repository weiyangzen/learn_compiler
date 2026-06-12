# Research: sources/linux/drivers/vhost/test.h

## Purpose
`test.h` is the private ioctl header for the vhost test backend. It defines the include guard and the two test-specific ioctl numbers used by `test.c`.

## Important APIs/Data Structures
- `VHOST_TEST_RUN` is an `_IOW(VHOST_VIRTIO, 0x31, int)` ioctl. `test.c` interprets the integer as a boolean that starts or stops the test device.
- `VHOST_TEST_SET_BACKEND` is an `_IOW(VHOST_VIRTIO, 0x32, int)` ioctl. `test.c` reads it as a `struct vhost_vring_file` from userspace, following the same backend-setting convention used by other vhost devices.
- The file does not define structures; it relies on the public vhost ioctl namespace and types from `<linux/vhost.h>` included by its user.

## Control Flow
This header has no executable control flow. Its constants feed `vhost_test_ioctl()` in `test.c`: `VHOST_TEST_RUN` dispatches to `vhost_test_run()`, and `VHOST_TEST_SET_BACKEND` dispatches to `vhost_test_set_backend()` after copying the user-provided `struct vhost_vring_file`.

## Dependencies
- Depends on the vhost ioctl namespace macro `VHOST_VIRTIO`.
- Depends indirectly on ioctl encoding macros such as `_IOW`.
- Integrated by `test.c`; no other listed file includes it.

## Integration Points
- Provides the userspace/kernel ABI identifiers for `/dev/vhost-test`.
- Keeps test-specific commands separate from generic `VHOST_SET_OWNER`, memory-table, feature, and vring ioctls.

## Risks
- The `_IOW` type argument for `VHOST_TEST_SET_BACKEND` is `int`, while `test.c` copies a `struct vhost_vring_file`; changing this ABI would affect userspace compatibility and ioctl size reporting.
- Command-number collisions within the `VHOST_VIRTIO` namespace would break dispatch, so new test ioctls need careful numbering.

## Test/Build Signals
- Header build coverage is provided when `test.c` compiles.
- ABI smoke tests should confirm that userspace can issue `VHOST_TEST_RUN` and `VHOST_TEST_SET_BACKEND` and that `test.c` dispatches to the expected handlers.
