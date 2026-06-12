# Research: sources/linux/include/media/davinci/vpif_types.h

## Purpose
This header defines platform configuration structures for TI DaVinci VPIF capture and display devices, including supported inputs/outputs, I2C subdevices, bus type, routing, and board callbacks.

## Important APIs/Data Structures
- `VPIF_CAPTURE_MAX_CHANNELS` and `VPIF_DISPLAY_MAX_CHANNELS` set two capture and two display channels.
- `enum vpif_if_type` describes BT.656, BT.1120, and raw Bayer interface modes.
- `struct vpif_interface` stores bus type plus horizontal, vertical, and field polarity bits.
- `struct vpif_subdev_info` wraps an I2C subdevice name and `i2c_board_info`.
- `struct vpif_output`, `vpif_display_chan_config`, and `vpif_display_config` describe display routes and clock/subdevice setup.
- `struct vpif_input`, `vpif_capture_chan_config`, and `vpif_capture_config` describe capture inputs, bus setup, routing callbacks, and async connection arrays.

## Control Flow
Platform code populates capture/display configuration before driver probe. During initialization the VPIF driver uses callback hooks such as `set_clock`, `setup_input_channel_mode`, and `setup_input_path`, registers or matches subdevices, and configures per-channel routing based on selected input or output.

## Dependencies
The header includes `<linux/i2c.h>` and uses V4L2 types such as `struct v4l2_output`, `struct v4l2_input`, and `struct v4l2_async_connection` from the surrounding media build environment.

## Integration Points
It connects platform board descriptions to VPIF V4L2 capture/display drivers and their I2C-controlled subdevices. The route fields map board-level input/output selections to subdevice routing operations.

## Risks
Callback signatures are board-specific and integer-heavy, so incorrect return values or route constants can fail late at runtime. Async connection arrays must match channel counts and sizes. Missing V4L2 type includes in consumers can surface as compile errors if include order changes.

## Test/Build Signals
Build tests should compile VPIF capture and display drivers using these structures. Runtime validation should switch all declared inputs/outputs, confirm I2C subdevice creation, verify clock setup, and test both channel limits.
