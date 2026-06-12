# Research: sources/linux/drivers/media/usb/hdpvr/Kconfig

## Purpose
Defines the kernel configuration symbol for Hauppauge HD PVR USB support. It controls whether the `hdpvr` V4L2 driver is built into the kernel, built as a module, or omitted.

## Important APIs/Data Structures
- `config VIDEO_HDPVR` is a tristate option labeled `Hauppauge HD PVR support`.
- `depends on VIDEO_DEV` requires the V4L2 video-device core before this driver can be selected.
- The help text documents the module name as `hdpvr`.

## Control Flow
Kconfig evaluation exposes `VIDEO_HDPVR` only when `VIDEO_DEV` is available. If selected as `m` or `y`, the sibling Makefile uses `obj-$(CONFIG_VIDEO_HDPVR)` to include the driver objects in the build.

## Dependencies
Direct dependency is `VIDEO_DEV`. The implementation files also use USB, V4L2 controls, optional I2C, workqueues, and media helpers, but those are not expressed in this small Kconfig fragment.

## Integration Points
Feeds the media USB build system through `CONFIG_VIDEO_HDPVR`. It is the configuration entry users or defconfigs select before compiling `hdpvr-control.o`, `hdpvr-core.o`, `hdpvr-video.o`, and `hdpvr-i2c.o` into `hdpvr.o`.

## Risks
The Kconfig is minimal and does not explicitly select helper libraries such as V4L2 controls or I2C support. Optional I2C use is guarded in source, but build assumptions must still be satisfied by the broader media subsystem.

## Test/Build Signals
`CONFIG_VIDEO_HDPVR=m` should produce `hdpvr.ko`; `CONFIG_VIDEO_HDPVR=y` should link the driver into the kernel. Menuconfig should hide this entry when `VIDEO_DEV` is unavailable.
