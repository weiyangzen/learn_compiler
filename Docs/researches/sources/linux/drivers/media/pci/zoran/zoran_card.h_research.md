# Research: sources/linux/drivers/media/pci/zoran/zoran_card.h

## Purpose
This small header exposes card/probe-side constants and functions needed by the Zoran device and V4L2 queue layers.

## Important APIs/Data Structures
`BUZ_MAX` limits the driver to four cards. `zoran_template` is the shared `video_device` template defined in `zoran_driver.c`. Exported functions include `zoran_check_jpg_settings()`, `zoran_open_init_params()`, `zoran_vdev_release()`, and `zr36016_write()`.

## Control Flow
There is no executable flow. The prototypes allow card setup to initialize defaults, queue/ioctl code to validate JPEG settings, V4L2 device code to release allocated video devices, and `zoran_device.c` to trigger the ZR36016 VFE through the codec API during JPEG start.

## Dependencies
This header assumes `struct zoran`, `struct zoran_jpg_settings`, `struct video_device`, and `struct videocodec` are already visible through including order, typically via `zoran.h` and `videocodec.h`.

## Integration Points
`zoran_card.c` implements all functions except `zoran_template`, which comes from `zoran_driver.c`. `zoran_device.c` calls `zr36016_write()` in the combined ZR36016/ZR36050 path. `zoran_driver.c` relies on `zoran_check_jpg_settings()` for compressed format and crop validation.

## Risks
The low `BUZ_MAX` limit must match module parameter arrays in `zoran_card.c`. The exported `zr36016_write()` bridges directly into codec register access and is only valid when the attached VFE is a ZR36016.

## Test/Build Signals
Compilation validates that prototypes match their definitions. Runtime validation includes honoring the four-card limit and correct JPEG setting validation from both probe defaults and V4L2 ioctl paths.
