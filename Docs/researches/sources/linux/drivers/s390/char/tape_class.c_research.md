# Research: sources/linux/drivers/s390/char/tape_class.c

## Purpose
`tape_class.c` implements the small device-class helper used by the tape frontend. It registers a `tape390` class, creates one character device and class device per logical tape mode, and creates sysfs links from the physical ccw device to each logical mode.

## Important APIs/Data Structures
The central object is `struct tape_class_device` from `tape_class.h`, containing a `struct cdev`, a class `struct device`, and sanitized names. Public APIs are `register_tape_dev()`, `unregister_tape_dev()`, `tape_class_init()`, and `tape_class_exit()`.

## Control Flow
`tape_class_init()` registers the static class. `register_tape_dev()` allocates a class-device wrapper, sanitizes slashes in device and mode names, allocates and adds a `cdev`, creates the class device under `tape390`, and then creates a mode-name symlink under the parent physical device. Failure paths unwind the class device, cdev, and wrapper allocation. `unregister_tape_dev()` removes the symlink, destroys the class device, deletes the cdev, and frees the wrapper.

## Dependencies
The file depends on Linux class, cdev, device, sysfs, and slab allocation APIs. It is intentionally independent of tape core state except through the parent `struct device` and supplied file operations.

## Integration Points
`tape_char.c` calls `register_tape_dev()` for `ntibmN` and `rtibmN` during device online and `unregister_tape_dev()` during cleanup. `tape_core.c` calls the class lifecycle helpers during tape module init and exit.

## Risks
Registration is a multi-step resource sequence; missing an unwind step leaks a cdev, class device, or sysfs link. Name sanitization replaces `/` with `!`, so callers should not depend on path-like names. The caller owns major/minor allocation and must unregister before freeing the parent tape device.

## Test/Build Signals
Build signals are simple linkage against `tape_class.h` and device-core APIs. Runtime validation includes presence of the `tape390` class, expected logical device nodes, physical-device symlinks named for rewinding and non-rewinding modes, and clean removal during tape offline or module unload.
