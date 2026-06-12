# Research: sources/linux/drivers/media/mc/mc-devnode.c

## Purpose
This file implements generic `/dev/mediaN` character-device infrastructure. It allocates media minors, registers the media bus type, wraps file operations with registration checks, and manages devnode lifetime through device references.

## Important APIs/Data Structures
- `MEDIA_NUM_DEVICES` limits dynamic media minors to 256.
- Global `media_dev_t`, `media_devnode_nums`, and `media_devnode_lock` manage major/minor allocation and open/unregister serialization.
- `media_devnode_fops` wraps read, write, ioctl, compat ioctl, poll, open, and release.
- `media_devnode_register()`, `media_devnode_unregister_prepare()`, and `media_devnode_unregister()` are the primary exported devnode lifecycle functions.

## Control Flow
Initialization allocates a character-device region and registers the `media` bus. Registering a devnode finds a free minor, initializes the embedded `device` and `cdev`, marks it registered, and calls `cdev_device_add()`. Open takes the global lock, verifies the registered flag, grabs a device reference, stores the devnode in `private_data`, and calls driver-specific open if present. Read/write/ioctl/poll wrappers reject unregistered devices and delegate to the media file operations. Unregister prepare clears the registered flag to stop new opens; unregister removes the cdev/device, clears the minor bit, and drops the device reference.

## Dependencies
- Linux char-device, device model, bus, bitmap, mutex, user I/O, poll, and optional compat ioctl support.
- Media device/devnode definitions from `media-devnode.h` and `media-device.h`.

## Integration Points
- `mc-device.c` uses this layer to expose each `media_device` as `/dev/mediaN`.
- The global `media_debugfs_root` is shared with media-device debugfs creation.
- File operations are delegated through `struct media_file_operations`, keeping devnode mechanics separate from media-controller ABI handling.

## Risks
- Open/unregister race handling depends on holding `media_devnode_lock` across registered checks and `get_device()`.
- Error paths during minor allocation and `cdev_device_add()` must balance minor bits and references.
- Wrappers return `-EIO`, `-EINVAL`, or poll error flags for unregistered or unsupported operations; callers should not assume direct driver error codes.

## Test/Build Signals
- Build as part of `mc.o` when media support is enabled.
- Runtime tests should create/remove media devices repeatedly, attempt opens during unregister, and verify minor reuse.
- Compat ioctl builds need `CONFIG_COMPAT` coverage.
