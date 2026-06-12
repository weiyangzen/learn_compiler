# Research: sources/linux/drivers/staging/media/atomisp/i2c/atomisp-ov2722.c

## Purpose
This file implements the low-level V4L2 I2C subdevice driver for the OmniVision OV2722/OV2720 camera sensor in the atomisp staging stack. It handles register I/O, sensor power sequencing, mode programming, exposure control, stream start/stop, format enumeration, ACPI matching, and registration with the atomisp G-Min platform layer.

## Important APIs and Data Structures
The primary exported integration is the `i2c_driver` named `ov2722`, with `ov2722_probe()` and `ov2722_remove()` as lifecycle hooks. Sensor operations are exposed through `struct v4l2_subdev_ops`, split into core, video, pad, and sensor ops. Register access is centralized in `ov2722_read_reg()`, `ov2722_write_reg()`, and `ov2722_write_reg_array()`, using `struct ov2722_reg`, `struct ov2722_write_ctrl`, and mode tables from `ov2722.h`. Runtime state lives in `struct ov2722_device`, including the selected resolution, V4L2 controls, platform callbacks, frame timing, media pad, and mutex.

## Control Flow
Probe allocates and initializes `struct ov2722_device`, attaches V4L2 subdev operations, asks G-Min for `camera_sensor_platform_data`, powers/configures/detects the sensor through `ov2722_s_config()`, initializes controls, sets media entity metadata, and registers the subdevice with atomisp. Power-up enables rails, waits, toggles GPIOs, enables the sensor clock, then waits before I2C access; power-down reverses clock, GPIO, and regulator state. Format setting finds the nearest preview resolution, updates frame timing, resets the sensor, writes the selected register list, and retries power cycling up to `OV2722_POWER_UP_RETRY_NUM` if startup fails. Streaming writes `OV2722_SW_STREAM`; exposure IOCTLs update VTS/HTS, coarse integration, analog gain, and RGB digital gains.

## Dependencies
The driver depends on Linux I2C transfers, V4L2 subdev/control/media-entity APIs, ACPI device matching, atomisp private exposure IOCTL definitions, the G-Min platform helper, and the OV2722 register/mode definitions in `ov2722.h`. It expects board/platform callbacks for regulators, GPIOs, clocking, and CSI setup through `struct camera_sensor_platform_data`.

## Integration Points
The ACPI ID `INT33FB` binds this driver to firmware-described hardware. `gmin_camera_platform_data()` supplies CSI format/bayer metadata and platform callbacks, while `atomisp_register_i2c_module()` and `atomisp_gmin_remove_subdev()` connect/disconnect the subdevice from atomisp. Atomisp userspace or core code can call `ATOMISP_IOC_S_EXPOSURE`, enumerate the raw Bayer media bus code and frame sizes, query skip frames, and read the volatile link-frequency control.

## Risks
Register-array batching assumes consecutive addresses and supported 8/16-bit token types; malformed tables or nonconsecutive entries rely on correct flush behavior. `ov2722_detect()` does not check individual read return values before building the ID. `ov2722_set_fmt()` sets GRBG on set and BGGR on get, which may be intentional platform metadata handling or a mismatch to watch. Power sequencing is tightly coupled to platform callbacks and timing delays, and the startup retry path can repeatedly power cycle hardware. Removal assumes `platform_data` and `csi_cfg` are valid after a successful enough probe.

## Test and Build Signals
Build signals include successful compilation with the atomisp staging I2C sensor objects, V4L2 subdev APIs, and the private atomisp headers. Runtime signals include ACPI probe on `INT33FB`, successful chip ID read of `0x2722` or `0x2720`, media entity registration, frame-size enumeration for the three preview modes, successful register programming during `set_fmt`, correct volatile `V4L2_CID_LINK_FREQ`, and stable stream on/off transitions through `OV2722_SW_STREAM`.
