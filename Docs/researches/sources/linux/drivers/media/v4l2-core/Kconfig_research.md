# Research: sources/linux/drivers/media/v4l2-core/Kconfig

## Purpose

This Kconfig file defines generic V4L2 core configuration symbols used by media drivers and helper modules. It controls optional V4L2 subdevice APIs, debug features, old minor allocation behavior, tuner support, codec/stateless helpers, async/fwnode/CCI helpers, flash LED integration, and ISP helper support.

## Important APIs/Data Structures

- `VIDEO_V4L2_I2C` is a hidden bool enabled by default when both `I2C` and `VIDEO_DEV` are present.
- `VIDEO_V4L2_SUBDEV_API` enables the userspace-visible subdevice pad-level API and depends on `VIDEO_DEV` plus `MEDIA_CONTROLLER`.
- `VIDEO_ADV_DEBUG` and `VIDEO_FIXED_MINOR_RANGES` are user-visible bool options for advanced driver debugging and legacy minor-number allocation.
- `VIDEO_TUNER`, `V4L2_JPEG_HELPER`, `V4L2_H264`, `V4L2_VP9`, and `V4L2_MEM2MEM_DEV` are tristate helper symbols selected or depended on by drivers.
- `V4L2_FLASH_LED_CLASS` is a user-visible tristate that depends on `VIDEO_DEV` and `LEDS_CLASS_FLASH`, and selects media-controller, async, and subdevice API support.
- `V4L2_FWNODE`, `V4L2_ASYNC`, `V4L2_CCI`, `V4L2_CCI_I2C`, and `V4L2_ISP` are helper symbols for firmware-node parsing, asynchronous subdevice binding, MIPI CCI access, I2C-backed CCI regmaps, and ISP helpers.

## Control Flow

- Kconfig resolution starts from symbols selected by concrete drivers. For example, a driver selecting `V4L2_FWNODE` also selects `V4L2_ASYNC`.
- Dependency checks gate symbols: `V4L2_MEM2MEM_DEV` and `V4L2_ISP` require `VIDEOBUF2_CORE`; `V4L2_CCI_I2C` requires `I2C` and selects `REGMAP_I2C` plus `V4L2_CCI`.
- User-visible options expose help text for enabling the V4L2 subdevice userspace API, advanced debug functionality, fixed minor ranges, and V4L2 flash LED support.
- Hidden tristates become build inputs for the V4L2 core Makefile, deciding which helper objects are compiled as built-in, modules, or omitted.

## Dependencies

- Core media symbols: `VIDEO_DEV`, `MEDIA_CONTROLLER`, and `VIDEOBUF2_CORE`.
- Bus/framework symbols: `I2C`, `REGMAP_I2C`, and `LEDS_CLASS_FLASH`.
- Downstream Makefile entries in the same directory consume these symbols to build `tuner.o`, `v4l2-async.o`, `v4l2-cci.o`, `v4l2-fwnode.o`, codec helpers, mem2mem, flash, and ISP helpers.

## Integration Points

- Media drivers select these helpers to gain common V4L2 functionality without directly editing the V4L2 core build.
- The V4L2 core Makefile maps these symbols to object files and composite modules.
- `VIDEO_V4L2_SUBDEV_API` changes userspace-visible subdevice behavior for camera pipelines using pad-level format, size, and frame-rate configuration.
- `V4L2_CCI_I2C` wires camera-sensor register helpers to the regmap I2C backend used by `v4l2-cci.c`.

## Risks

- Incorrect `select` relationships can force incompatible dependencies. For example, selecting fwnode/async helpers without required media-controller assumptions can create build combinations that drivers did not expect.
- Hidden tristates make dependency ownership less visible to users; driver Kconfig entries must select the correct helper symbols.
- `VIDEO_FIXED_MINOR_RANGES` intentionally preserves old behavior and can conflict with modern udev expectations if enabled unnecessarily.
- The comment convention says some symbols are used by drivers needing specific modules; changing names or tristate semantics requires matching Makefile and driver updates.

## Test/Build Signals

- Build signal: enabling each symbol should produce the matching object in `v4l2-core/Makefile` without unresolved symbols.
- Configuration signal: `make menuconfig` should show only the intended user-visible options and keep helper symbols hidden unless selected.
- Dependency signal: combinations without `I2C`, `VIDEO_DEV`, `MEDIA_CONTROLLER`, or `VIDEOBUF2_CORE` should disable or hide dependent options as declared.
