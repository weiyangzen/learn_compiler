# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-sysfs.c

## Purpose

`pvrusb2-sysfs.c` implements optional sysfs exposure for pvrusb2 devices. It registers a `pvrusb2` class, creates one class device per pvrusb2 context, exposes fixed identity/minor-number attributes, dynamically creates one sysfs group per hardware control, and optionally exposes debug command/status files.

## Important APIs and Data Structures

`struct pvr2_sysfs` owns the context channel, class device pointer, optional debug interface, linked list of control items, fixed device attributes, and creation flags for cleanup.

`struct pvr2_sysfs_ctl_item` owns sysfs attributes for one control: name, type, min/max/default/current/custom values, enum values, bit values, a `pvr2_ctrl` pointer, control ID, group metadata, creation flag, and linked-list pointer.

Public functions are `pvr2_sysfs_class_create`, `pvr2_sysfs_class_destroy`, and `pvr2_sysfs_create`. Attribute show/store helpers translate between sysfs text and pvrusb2 control APIs.

## Control Flow

Class creation registers `pvr2_class`. Per-context creation allocates `pvr2_sysfs`, initializes a `pvr2_channel`, sets a disconnect check function, creates a class device named from the hardware identifier, registers fixed identity attributes, then iterates hardware controls to create `ctl_<name>` groups.

For each control, `pvr2_sysfs_add_control` adds common attributes and type-specific attributes. Writable controls get writable current/custom value attributes. Store operations parse symbolic values, set masked control values, and call `pvr2_hdw_commit_ctl`.

Disconnect is handled through the channel check function: once the context disconnect flag is set, sysfs files/groups are removed, the device is unregistered, the channel is released, and the sysfs object is freed.

## Dependencies

The file depends on Linux device/sysfs APIs, allocation and string helpers, `pvrusb2-context.h`, `pvrusb2-hdw.h`, `pvrusb2-debug.h`, and optionally `pvrusb2-debugifc.h`.

## Integration Points

`pvrusb2-main.c` creates and destroys the class at module boundaries and calls per-device creation from the attach callback. The sysfs layer uses hardware APIs for identity, V4L minor numbers, control enumeration, control symbolic conversion, and commits.

## Risks

Dynamic sysfs group creation can partially fail; the code records creation flags and removes only successfully created attributes/groups. Control stores immediately commit to hardware, so sysfs writes can pause or reconfigure the streaming pipeline.

Device lifetime is tied to `pvr2_channel` disconnect polling and parent device references. Incorrect ordering could leave sysfs attributes pointing at a disconnected hardware object, but the implementation attempts to destroy the class device as soon as the context disconnect flag appears.

## Test and Build Signals

Builds should cover `CONFIG_VIDEO_PVRUSB2_SYSFS` and optional `CONFIG_VIDEO_PVRUSB2_DEBUGIFC`. Runtime validation includes class registration, per-device sysfs entries, readable fixed attributes, one group per hardware control, writable controls changing hardware state, debug files when enabled, and clean file removal on USB disconnect.
