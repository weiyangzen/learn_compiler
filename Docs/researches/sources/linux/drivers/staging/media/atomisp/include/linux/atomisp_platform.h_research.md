# Research: sources/linux/drivers/staging/media/atomisp/include/linux/atomisp_platform.h

## Purpose
This header defines atomisp platform-level sensor and CSI metadata. It describes Bayer order, input stream IDs, CSI input formats, sensor subdevice table entries, multi-stream virtual-channel configuration, board power/clock/CSI callbacks, MIPI information, registration helpers, and SoC detection macros.

## Important APIs and Data Structures
Important enums are `atomisp_bayer_order`, `atomisp_input_stream_id`, and `atomisp_input_format`. Important structures are `intel_v4l2_subdev_table`, `atomisp_isys_config_info`, `atomisp_input_stream_info`, `camera_sensor_platform_data`, and `camera_mipi_info`. Declared functions include `atomisp_platform_get_subdevs()`, `atomisp_register_sensor_no_gmin()`, and `atomisp_unregister_subdev()`. SoC macros include `IS_MFLD`, `IS_BYT`, `IS_CHT`, `IS_MRFD`, `IS_MOFD`, and `IS_ISP2401`.

## Control Flow
The header defines how platform code and sensor drivers exchange configuration. Platform or G-Min code creates `camera_sensor_platform_data` and `camera_mipi_info`; sensor drivers use callbacks to control power rails, GPIOs, clocks, and CSI routing, while atomisp core reads MIPI port, lane count, input format, Bayer order, and metadata dimensions. Non-G-Min sensor registration can pass lanes, input format, and Bayer order directly.

## Dependencies
It depends on x86 CPU identification headers, I2C, V4L2 subdev types, and `atomisp.h` for camera port definitions and shared atomisp ABI types. The SoC macros rely on `boot_cpu_data.x86_vfm` values.

## Integration Points
Sensor headers in this work item embed `struct camera_sensor_platform_data` pointers in sensor-private device structures. The OV2722 driver requests `ATOMISP_INPUT_FORMAT_RAW_10` and `atomisp_bayer_order_grbg` through the G-Min helper, then uses the returned callbacks for power sequencing and CSI setup. Atomisp core uses `camera_mipi_info` as host data returned by `v4l2_get_subdev_hostdata()`.

## Risks
The callback interface is pointer-heavy and has no local validation beyond what individual drivers add. Incorrect lane count, input format, or Bayer order can produce valid electrical streaming with wrong image interpretation. `ATOMISP_INPUT_STREAM_GENERAL` and `ATOMISP_INPUT_STREAM_CAPTURE` both equal zero, which is intentional aliasing but can surprise generic enum handling. SoC detection macros are x86-specific and assume the CPU model identifiers are available.

## Test and Build Signals
Build signals include successful compilation of sensor and platform code using the enums and callback structures. Runtime signals include valid subdevice registration, correct hostdata from `v4l2_get_subdev_hostdata()`, working regulator/GPIO/clock/CSI callbacks, correct CSI lane and format configuration, and expected SoC macro selection for ISP2400/ISP2401 paths.
