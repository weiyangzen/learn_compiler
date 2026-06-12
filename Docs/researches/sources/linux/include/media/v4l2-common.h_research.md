# Research: sources/linux/include/media/v4l2-common.h

## Purpose
Collects shared internal V4L2 helper APIs for logging, I2C/SPI subdevice creation, tuner configuration, image sizing, stream parameters, pixel-format metadata, link frequency, sensor clocks, timestamps, and colorimetry validation.

## Important APIs/Data Structures
- v4l_* and v4l2_* logging macros standardize I2C client and V4L2 device messages.
- v4l2_ctrl_query_fill() fills legacy queryctrl metadata.
- enum v4l2_i2c_tuner_type and v4l2_i2c_* helpers instantiate/name/init/unregister I2C subdevices and return tuner probe addresses when CONFIG_VIDEO_V4L2_I2C is enabled.
- v4l2_spi_* helpers instantiate/init/unregister SPI subdevices when CONFIG_SPI is enabled.
- struct v4l2_priv_tun_config, TUNER_SET_CONFIG, and VIDIOC_INT_RESET preserve legacy internal ioctls.
- v4l_bound_align_image(), v4l2_find_nearest_size*(), v4l2_g_parm_cap(), and v4l2_s_parm_cap() assist format and stream parameter negotiation.
- enum v4l2_pixel_encoding, struct v4l2_format_info, v4l2_format_info(), fill_pixfmt helpers, and format classification inlines describe FourCC layouts.
- v4l2_get_link_freq(), v4l2_get_active_data_lanes(), v4l2_link_freq_to_bitmap(), sensor clock helpers, timestamp helpers, and colorimetry validity inlines cover common media plumbing.

## Control Flow
Drivers use logging macros around I2C/V4L2 devices, create subdevices through bus-specific helpers, bound and align requested formats, select nearest supported sizes, fill V4L2 pixel structures from format metadata, derive link/lane information from transmitter pads or firmware, and normalize timestamps/colorimetry.

## Dependencies
- linux/time.h, linux/i2c.h, linux/spi/spi.h
- media/v4l2-dev.h
- CONFIG_VIDEO_V4L2_I2C, CONFIG_SPI, and CONFIG_MEDIA_CONTROLLER gates.

## Integration Points
- Shared by low-level V4L2 I2C/SPI drivers, camera sensors, bridge drivers, and format negotiation code.
- Interacts with media pads, V4L2 controls, firmware link-frequency properties, clocks, and video_device capabilities.

## Risks
- Several helpers are legacy/internal and should not become userspace ABI.
- Config-disabled bus helpers return NULL/no-op, so callers must handle absence.
- v4l2_find_nearest_size* macros require u32 width/height fields and enforce that with BUILD_BUG_ON.
- Link frequency fallback depends on controls if get_mbus_config fails.
- Timestamp conversion preserves compatibility with 32-bit userspace quirks.

## Test/Build Signals
Build with I2C/SPI/media-controller combinations. Runtime/functional tests should cover subdevice creation failure paths, size alignment edge cases, nearest-size selection, format-info plane calculations, link frequency from mbus config and controls, lane-count validation, sensor clock fallback, and colorimetry validation.
