# Research: sources/linux/drivers/media/v4l2-core/v4l2-spi.c

## Purpose
This file supplies small SPI-specific helper routines for V4L2 subdevices. It initializes subdevices backed by `struct spi_device`, creates new SPI-backed V4L2 subdevices from board information, and unregisters SPI devices that were dynamically created.

## Important APIs/Data Structures
The exported APIs are `v4l2_spi_subdev_init()`, `v4l2_spi_new_subdev()`, and `v4l2_spi_subdev_unregister()`. The key structures are `struct v4l2_subdev`, `struct spi_device`, `struct spi_controller`, `struct spi_board_info`, and `struct v4l2_device`.

## Control Flow
`v4l2_spi_subdev_init()` calls `v4l2_subdev_init()`, marks the subdevice with `V4L2_SUBDEV_FL_IS_SPI`, copies the SPI driver module owner, stores the device pointer, links SPI driver data and V4L2 subdev private data in both directions, and formats a subdevice name from driver and device names. `v4l2_spi_new_subdev()` optionally requests the module named by `info->modalias`, creates a new SPI device on the supplied controller, verifies that a driver bound, pins the driver module with `try_module_get()`, retrieves the V4L2 subdev from SPI driver data, registers it with the V4L2 device, then drops the temporary module reference. On failure it unregisters the SPI device. `v4l2_spi_subdev_unregister()` unregisters only dynamically-created SPI devices, avoiding devices described by OF or generic firmware nodes.

## Dependencies
The file depends on Linux SPI core registration, module reference management, and V4L2 device/subdevice helpers. It expects the SPI driver probe path to call `v4l2_spi_subdev_init()` so that `spi_get_drvdata()` returns a valid subdev before V4L2 registration.

## Integration Points
Board-file or non-firmware-enumerated V4L2 drivers can use `v4l2_spi_new_subdev()` to instantiate and register SPI camera or media ancillary chips. SPI client drivers use `v4l2_spi_subdev_init()` during probe. V4L2 unregister paths can call `v4l2_spi_subdev_unregister()` as a companion helper.

## Risks
If an SPI driver binds but does not set a V4L2 subdev as driver data, registration will dereference an invalid `sd` path. Dynamic creation relies on module aliases and synchronous driver binding; absent drivers cause cleanup and NULL return. The unregister helper intentionally skips firmware-described devices, so callers must not expect it to tear down OF/ACPI-managed hardware.

## Test/Build Signals
Build coverage comes from V4L2 core SPI helper compilation. Runtime validation should check dynamic SPI device creation with a valid modalias, failure cleanup when no driver binds, correct module reference balancing, successful V4L2 subdev registration, and no unregister of firmware-owned SPI devices.
