# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-sysfs.h

## Purpose

`pvrusb2-sysfs.h` declares optional sysfs integration for pvrusb2. It presents class lifecycle and per-context sysfs creation APIs, with inline no-op fallbacks when `CONFIG_VIDEO_PVRUSB2_SYSFS` is disabled.

## Important APIs and Data Structures

The header declares `pvr2_sysfs_class_create`, `pvr2_sysfs_class_destroy`, and `pvr2_sysfs_create`. It includes `pvrusb2-context.h` because per-device sysfs creation is tied to a `struct pvr2_context`.

When sysfs support is disabled, all three functions compile as empty inline functions.

## Control Flow

Module initialization creates the sysfs class before USB driver registration. Probe/context setup calls `pvr2_sysfs_create` for each device. Module exit destroys the class after the USB driver and global context are shut down. With sysfs disabled, the same calls remain valid and do nothing.

## Dependencies

This header depends on Linux list and sysfs headers plus the pvrusb2 context type. The implementation depends on device class registration, device attributes, pvrusb2 hardware/control APIs, and optionally the debug interface.

## Integration Points

`pvrusb2-main.c` calls class create/destroy and creates per-device sysfs channels as part of attach setup. `pvrusb2-sysfs.c` implements the real class device, attributes, control groups, and disconnect cleanup.

## Risks

The conditional API makes it easy for callers to ignore build-time sysfs availability, which is intended. The risk is mostly lifecycle ordering: class creation must precede per-device registration, and class destruction must wait until per-device sysfs devices are gone.

## Test and Build Signals

Builds should be checked with `CONFIG_VIDEO_PVRUSB2_SYSFS` enabled and disabled. Runtime signals with sysfs enabled include a registered `pvrusb2` class, per-device entries, readable identity attributes, dynamic control groups, and clean removal on disconnect.
