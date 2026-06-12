# Research: sources/linux/drivers/gpu/drm/udl/udl_drv.c

## Purpose
Implements USB-driver entry points and DRM device creation/registration for DisplayLink UDL adapters.

## Important APIs and Data Structures
Defines USB suspend/resume/reset-resume callbacks, `udl_driver_create()`, `udl_usb_probe()`, `udl_usb_disconnect()`, the DRM driver descriptor, USB ID table, and `usb_driver` registration. It uses `struct udl_device` from `udl_drv.h`.

## Control Flow
Probe allocates and initializes a DRM-backed `udl_device`, calls `udl_init()`, registers the DRM device, stores interface data, and starts DRM clients. Disconnect unregisters the DRM device, drops USB resources, clears interface data, and releases the managed reference. Suspend disables polling and synchronizes pending URBs; resume restarts polling; reset-resume also reselects the standard channel.

## Dependencies
Depends on Linux USB module APIs, DRM driver/file/ioctl/core helpers, shmem GEM, managed DRM allocation, fbdev shmem, modeset helpers, and local UDL internals.

## Integration Points
Calls `udl_init()`, `udl_drop_usb()`, `udl_sync_pending_urbs()`, and `udl_select_std_channel()` from `udl_main.c`; mode setup is reached through `udl_init()`.

## Risks
Disconnect and suspend paths must coordinate with in-flight URBs. Probe failure must release DRM references correctly. Reset-resume assumes the USB control channel can be selected again.

## Test and Build Signals
Signals include USB probe on DisplayLink IDs, DRM registration, clean disconnect with no URB leaks, suspend/resume behavior, and successful generic client setup.
