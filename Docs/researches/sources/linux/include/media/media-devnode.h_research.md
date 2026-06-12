# Research: sources/linux/include/media/media-devnode.h

## Purpose
Defines the media character device node abstraction and registration/unregistration APIs.

## Important APIs/Data Structures
- struct media_file_operations mirrors file operations for media devnodes.
- struct media_devnode stores media_device pointer, fops, embedded device/cdev, parent, minor, flags, and release callback.
- media_devnode_register(), media_devnode_unregister_prepare(), and media_devnode_unregister() manage cdev/device lifetime.
- media_devnode_data() retrieves devnode from file private data; media_devnode_is_registered() checks MEDIA_FLAG_REGISTERED.
- media_debugfs_root exposes the top-level debugfs directory.

## Control Flow
Registration allocates a minor and publishes the character device; unregister_prepare clears the registered bit before unregister to close the race with open; release is called from device release after unregister lifecycle completes.

## Dependencies
- linux/poll.h, fs.h, device.h, cdev.h, debugfs.h
- struct media_device forward declaration.

## Integration Points
- Used by media-device.h to expose /dev/media* nodes and by file operations handling ioctls/poll/open/release.

## Risks
- If register fails, release is not called, so the caller owns cleanup.
- Drivers must not manipulate MEDIA_FLAG_REGISTERED directly.
- Unregister should follow unregister_prepare to avoid open/unregister races.

## Test/Build Signals
Build media controller core and exercise open/ioctl/poll paths, failed registration cleanup, unregister while opens race, and release callback execution.
