# Research: sources/linux/drivers/staging/media/atomisp/include/linux/atomisp_gmin_platform.h

## Purpose
This header declares the G-Min platform helper interface for atomisp sensor drivers. It lets I2C sensor subdevices obtain board-specific platform data and register or remove themselves from the atomisp camera platform layer.

## Important APIs and Data Structures
The declared APIs are `atomisp_register_i2c_module()`, `atomisp_gmin_remove_subdev()`, `gmin_get_var_int()`, and `gmin_camera_platform_data()`. The main data dependency is `struct camera_sensor_platform_data` from `atomisp_platform.h`, plus `enum atomisp_input_format` and `enum atomisp_bayer_order` for CSI format metadata.

## Control Flow
A sensor driver typically calls `gmin_camera_platform_data()` during probe with its V4L2 subdev, CSI input format, and Bayer order. The returned platform data supplies power, GPIO, clock, and CSI callbacks. After local V4L2/media initialization, the driver calls `atomisp_register_i2c_module()`; removal calls `atomisp_gmin_remove_subdev()`. `gmin_get_var_int()` provides integer platform/firmware variable lookup with a default fallback.

## Dependencies
It depends directly on `atomisp_platform.h` and indirectly on V4L2 subdev types and atomisp CSI enums. Implementations depend on the atomisp G-Min platform code and firmware/device properties, but this header only exposes the contract.

## Integration Points
The OV2722 driver uses `gmin_camera_platform_data()` to acquire platform callbacks and `atomisp_register_i2c_module()`/`atomisp_gmin_remove_subdev()` for lifecycle integration. Other atomisp I2C sensors follow the same pattern to avoid hard-coding board power sequencing and CSI routing.

## Risks
The API returns a platform-data pointer that sensor drivers usually trust, so missing callbacks can cause NULL calls unless implementations populate safe stubs. CSI format and Bayer order are supplied by the sensor driver; wrong values can break ISP interpretation even if the sensor streams. Removal must be paired with registration and subdevice cleanup to avoid stale platform records.

## Test and Build Signals
Build signals include sensor drivers compiling against these declarations and matching callback signatures. Runtime signals include successful G-Min property lookup, valid platform callbacks for power and CSI setup, successful sensor registration after probe, and clean removal without dangling subdevice entries.
