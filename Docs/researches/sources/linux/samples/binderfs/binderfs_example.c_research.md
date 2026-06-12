# Research: sources/linux/samples/binderfs/binderfs_example.c

## Purpose
Demonstrates creating, using, and removing a binder device inside a binderfs mount in a private mount namespace.

## Important APIs/Data Structures
Uses `unshare(CLONE_NEWNS)`, recursive private remount, `mkdir`, `mount` with filesystem type `binder`, `/dev/binderfs/binder-control`, `ioctl(BINDER_CTL_ADD)`, and `struct binderfs_device`.

## Control Flow
`main` unshares the mount namespace, makes `/` private, ensures `/dev/binderfs` exists, mounts binderfs, fills device name `my-binder`, opens the control node, adds the device through ioctl, prints allocated major/minor/name, unlinks the device, then exits.

## Dependencies
Depends on binderfs support, Android binder UAPI headers, sufficient privileges for namespace/mount/ioctl operations, and `/dev` write access in the namespace.

## Integration Points
Built by the binderfs sample Makefile and exercises binderfs control-device ABI.

## Risks
The sample assumes `/dev/binderfs` is an acceptable mountpoint and does not unmount explicitly; cleanup relies on namespace teardown. It exits on most errors, and `memcpy` uses a fixed literal length without copying a terminator explicitly, relying on zero initialization.

## Test/Build Signals
Successful runtime prints allocated binder device metadata. Build requires `linux/android/binder.h` and `binderfs.h` through installed headers.
