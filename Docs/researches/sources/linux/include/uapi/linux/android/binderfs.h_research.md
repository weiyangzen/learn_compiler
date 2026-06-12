# Research: sources/linux/include/uapi/linux/android/binderfs.h

## Purpose
`binderfs.h` defines the binderfs control ioctl used to create Binder device nodes dynamically inside a binderfs mount.

## Important APIs/Data Structures
`BINDERFS_MAX_NAME` bounds device names. `struct binderfs_device` carries the requested device name and returns the allocated major and minor numbers. `BINDER_CTL_ADD` is the `_IOWR('b', 1, struct binderfs_device)` ioctl used on the binder-control node.

## Control Flow
Userspace mounts binderfs, opens the control device, fills a device name, calls `BINDER_CTL_ADD`, and receives major/minor values for the newly created Binder device.

## Dependencies
The header includes `linux/android/binder.h`, `linux/types.h`, and `linux/ioctl.h`.

## Integration Points
It integrates containers and Android userspace with Binder device provisioning without relying on static device nodes.

## Risks
Name length and termination must be handled carefully. Device creation is namespace-sensitive, and tooling must distinguish binderfs control ioctls from Binder transaction ioctls sharing the `'b'` ioctl namespace.

## Test/Build Signals
Signals include binderfs mount tests, control-device ioctl tests, name-length rejection, returned major/minor validation, and Binder smoke tests through the created device.
