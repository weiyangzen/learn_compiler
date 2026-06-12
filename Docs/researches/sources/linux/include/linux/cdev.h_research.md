# Research: sources/linux/include/linux/cdev.h

## Purpose
Defines the kernel character-device object and APIs for binding file operations to device numbers and device-model objects.

## Important APIs/Data Structures
`struct cdev` contains a kobject, owner module, file operations, list node, base device number, and count. APIs include `cdev_init()`, `cdev_alloc()`, `cdev_put()`, `cdev_add()`, `cdev_set_parent()`, `cdev_device_add()`, `cdev_device_del()`, `cdev_del()`, and `cd_forget()`.

## Control Flow
Drivers initialize or allocate a cdev, set operations and ownership, add it for a device-number range, optionally pair it with a `struct device`, and delete/put it during teardown.

## Dependencies
Includes kobject, device-number, list, and device headers.

## Integration Points
Used by character drivers, device model registration, inode lookup, and module lifetime management through file operations ownership.

## Risks
Device-number ranges and cdev lifetime must outlive open inodes. Parent kobjects should be set before adding when a device hierarchy is required.

## Test/Build Signals
Runtime tests should cover open/close through registered device numbers, add/delete ordering, device-managed add/del, and module unload with active file references.
