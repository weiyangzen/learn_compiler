# Research: sources/linux/drivers/media/i2c/alvium-csi2.c

## Purpose
This file implements the V4L2 I2C subdevice driver for Allied Vision Alvium CSI-2 cameras. It discovers camera capabilities through the Basic Control Register Map, configures CSI-2 lane/clock parameters, builds the supported media-bus format list, exposes sensor controls, and starts or stops image acquisition through BCRM handshake writes.

## Important APIs/data structures
- `alvium_csi2_default_fmt` defines the initial 640x480 UYVY media-bus format.
- `alvium_csi2_fmts[]` maps V4L2 media-bus codes to MIPI CSI-2 data types, BCRM Bayer pattern values, availability bits, and raw/non-raw classification.
- `alvium_read()` and `alvium_write()` wrap `cci_read()` and `cci_write()`, translating BCRM-relative register IDs by adding `alvium->bcrm_addr`.
- `alvium_write_hshake()` performs the BCRM write handshake around configuration changes.
- Hardware discovery helpers such as `alvium_get_hw_info()`, `alvium_get_hw_features_params()`, `alvium_get_avail_mipi_data_format()`, and `alvium_get_avail_bayer()` populate `struct alvium_dev`.
- V4L2 entry points include `alvium_s_stream()`, `alvium_set_fmt()`, `alvium_set_selection()`, `alvium_s_frame_interval()`, `alvium_g_volatile_ctrl()`, and `alvium_s_ctrl()`.
- Driver lifecycle is registered through `alvium_probe()`, `alvium_remove()`, `alvium_runtime_resume()`, `alvium_runtime_suspend()`, and `module_i2c_driver()`.

## Control flow
Probe allocates `struct alvium_dev`, initializes a CCI regmap, parses the firmware graph endpoint and link frequency, enables the optional `vcc-ext-in` regulator, checks the heartbeat register, reads BCRM version/address/feature information, configures CSI-2 lanes and clock, builds the runtime format table, enables runtime PM, initializes controls and the media entity, and registers the async subdevice.

Streaming locks the active subdevice state, resumes runtime PM, applies V4L2 controls, writes width/height/crop offsets, programs MIPI and optional Bayer format registers, then writes acquisition start. Stream-off writes acquisition stop and drops the runtime PM reference. Runtime resume powers the device and re-runs hardware init; runtime suspend disables power.

Format and selection operations are state-based. `alvium_set_fmt()` bounds requested dimensions, chooses the nearest supported format, and updates crop state. `alvium_set_mode()` writes active state dimensions and offsets to hardware at stream-on. Frame interval handling converts a requested fraction into the camera's microsecond frame-rate register range before writing it.

## Dependencies
The file depends on Linux I2C, regmap/CCI, runtime PM, regulators, V4L2 async/subdev/control/fwnode helpers, media entity support, and MIPI CSI-2 data type constants. It includes `alvium-csi2.h` for BCRM register definitions, feature bitfields, format enums, and `struct alvium_dev`.

## Integration points
The driver binds to device-tree compatible `alliedvision,alvium-csi2`. It consumes endpoint data from firmware, especially CSI-2 lane count and link frequencies, and exposes a camera-sensor source pad to media-controller pipelines. Host bridge drivers interact with it through V4L2 subdev pad, video, control, and runtime PM operations.

## Risks
The BCRM handshake is central to most configuration writes; timeout or stale handshake state prevents lane, clock, format, crop, and control changes from taking effect. Capability bitfields are cast directly from integer register values, so layout and endian assumptions must match firmware. Runtime PM has a long boot delay and intentionally avoids autosuspend, making usage-count balance important. This local source also contains suspicious details worth review: auto exposure writes `REG_BCRM_WHITE_BALANCE_AUTO_RW`, sharpness maximum is read from `REG_BCRM_BLACK_LEVEL_MAX_R`, and format/crop state updates use existing `fmt` dimensions before assigning the requested format.

## Test/build signals
Build signals are successful compilation with `CONFIG_VIDEO_ALVIUM_CSI2` or equivalent media I2C driver selection and no missing CCI/V4L2 helper symbols. Runtime signals include successful heartbeat detection, BCRM version and firmware logs, accepted CSI-2 lane/clock writes, nonempty supported format enumeration, successful async subdev registration, and visible frames after `s_stream(1)` with acquisition start/stop handshake writes.
