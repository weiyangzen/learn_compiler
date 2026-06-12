# Research: sources/linux/drivers/staging/media/max96712/Kconfig

## Purpose
This Kconfig entry exposes the Maxim MAX96712/MAX96724-style quad GMSL2 deserializer V4L2 subdevice driver as `CONFIG_VIDEO_MAX96712`.

## Important APIs/Data Structures
- `config VIDEO_MAX96712` is a tristate option named "Maxim MAX96712 Quad GMSL2 Deserializer support".
- Dependencies require I2C, OF GPIO support, and the V4L2 video device core.
- Selected symbols enable V4L2 firmware-node parsing, the V4L2 subdev API, and media-controller support.

## Control Flow
Kconfig does not execute at runtime. During configuration it determines whether `max96712.o` is built-in, modular, or omitted. Selecting this option also pulls in the helper subsystems required by the driver source.

## Dependencies
The entry depends on Linux media Kconfig symbols, I2C, OF GPIO, and video-device support. It selects `V4L2_FWNODE`, `VIDEO_V4L2_SUBDEV_API`, and `MEDIA_CONTROLLER`, matching the driver's use of fwnode endpoint parsing, subdevice registration, pads, and controls.

## Integration Points
The Makefile consumes `CONFIG_VIDEO_MAX96712` to build `max96712.o`. Device-tree users need a compatible node and graph endpoint for the driver to probe successfully.

## Risks
The dependency set is minimal and does not explicitly gate on OF graph support beyond OF GPIO, so build configurations must still provide the headers/APIs used by the C file. Enabling this staging driver exposes a subdevice that currently implements test-pattern generation rather than full link/video routing from remote serializers.

## Test/Build Signals
Expected build signal is that `CONFIG_VIDEO_MAX96712=m` produces a `max96712` module. Configuration failures would show as unmet I2C/OF_GPIO/VIDEO_DEV dependencies or missing selected media helpers.
