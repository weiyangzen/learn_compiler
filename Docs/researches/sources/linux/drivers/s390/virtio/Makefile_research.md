# Research: sources/linux/drivers/s390/virtio/Makefile

## Purpose
Builds the s390 virtio CCW transport driver when guest support is enabled.

## Important APIs/Data Structures
The single Kbuild rule is `obj-$(CONFIG_S390_GUEST) += virtio_ccw.o`.

## Control Flow
Kbuild includes `virtio_ccw.o` in the directory build only when `CONFIG_S390_GUEST` is enabled as built-in or module according to the kernel configuration.

## Dependencies
Depends on the `CONFIG_S390_GUEST` symbol and the `virtio_ccw.c` source file in the same directory.

## Integration Points
This connects the s390 guest build to the CCW-based virtio transport, allowing virtio devices exposed through the s390 channel subsystem to register.

## Risks
If `CONFIG_S390_GUEST` is disabled, the virtio CCW transport is not built. A stale object name here would silently omit the transport from the guest build.

## Test/Build Signals
Build an s390 guest kernel with `CONFIG_S390_GUEST=y` and verify `virtio_ccw.o` is compiled and linked; build with it disabled to confirm the object is omitted.
