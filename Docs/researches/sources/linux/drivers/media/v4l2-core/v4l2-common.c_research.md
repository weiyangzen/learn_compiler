# Research: sources/linux/drivers/media/v4l2-core/v4l2-common.c

## Purpose

This file implements shared V4L2 helper APIs for control query filling, image dimension alignment, nearest-size search, capture stream parameters, pixel-format metadata and size calculations, media bus link-frequency helpers, frame interval math, firmware link-frequency filtering, and sensor clock acquisition.

## Important APIs/Data Structures

- `v4l2_ctrl_query_fill()` fills legacy `struct v4l2_queryctrl` fields from a V4L2 control ID and caller-provided range values.
- `v4l_bound_align_image()` clamps and aligns width/height while satisfying combined size alignment.
- `__v4l2_find_nearest_size_conditional()` searches an array of size-bearing entries for the closest width/height, optionally filtered by a callback.
- `v4l2_g_parm_cap()` and `v4l2_s_parm_cap()` bridge capture stream-parameter ioctls to subdev frame-interval operations.
- `v4l2_format_info()` returns static `struct v4l2_format_info` metadata for many RGB, YUV, tiled, multiplanar, and Bayer pixel formats.
- `v4l2_fill_pixfmt_mp()` and `v4l2_fill_pixfmt()` compute bytes-per-line, plane counts, and image sizes from format metadata.
- Under `CONFIG_MEDIA_CONTROLLER`, `v4l2_get_link_freq()` and `v4l2_get_active_data_lanes()` query media-bus configuration from a subdevice pad.
- `v4l2_simplify_fraction()`, `v4l2_fraction_to_interval()`, `v4l2_link_freq_to_bitmap()`, and `__devm_v4l2_sensor_clk_get()` provide math, firmware-filtering, and sensor clock helper services.

## Control Flow

- Control query filling calls `v4l2_ctrl_fill()`, rejects unknown names, copies computed range/default/type/flags, and writes the control name.
- Image alignment clamps width and height individually, then increases whichever dimension can still gain alignment until the combined width/height alignment satisfies `salign`.
- Format lookup linearly scans a static table. Pixel-format fill helpers use the returned metadata to compute component-plane strides/heights and then either aggregate into one memory plane or fill per-plane sizes.
- Capture parameter helpers validate capture buffer types, expose read-buffer capability when the video device supports read/write, and call active-state subdev frame-interval operations.
- Link-frequency retrieval first asks the subdevice pad for `get_mbus_config`; if no direct link frequency is present, it falls back to `V4L2_CID_LINK_FREQ` or estimates from `V4L2_CID_PIXEL_RATE`.
- Fraction simplification uses continued fractions with bounded terms and threshold. Frame interval conversion multiplies by 10,000,000 in 32-bit arithmetic while reducing multiplier/denominator to avoid overflow.
- Sensor clock acquisition first tries `devm_clk_get_optional()`, optionally reads `clock-frequency`, sets an existing clock rate for legacy/non-OF cases, or registers a managed fixed-rate dummy clock when allowed.

## Dependencies

- V4L2 control, device, subdev, media pad, and pixel-format definitions.
- Kernel math helpers, clock framework, device properties, memory allocation, and exported symbol infrastructure.
- Media-controller support for link-frequency and active-lane helpers.
- Common clock framework for dummy fixed-rate sensor clocks when no real clock is provided.

## Integration Points

- Many V4L2 drivers call `v4l_bound_align_image()`, nearest-size helpers, and pixel-format fill helpers from their `try_fmt` or `set_fmt` implementations.
- Camera bridge and receiver drivers use link-frequency, active-lane, and link-frequency bitmap helpers to validate firmware endpoints and configure CSI receivers.
- Sensor drivers use `__devm_v4l2_sensor_clk_get()` through public wrappers to support both firmware-described clocks and legacy board files.
- UVC V4L2 code uses `v4l2_simplify_fraction()` and `v4l2_fraction_to_interval()` for frame interval ioctls.

## Risks

- The static pixel-format table is authoritative for helper calculations. Incorrect `mem_planes`, `comp_planes`, subsampling, block size, or bytes-per-pixel values propagate to buffer sizes across many drivers.
- `v4l2_fill_pixfmt()` rejects formats with multiple memory planes; callers must choose the multiplanar helper for those formats.
- Fraction simplification allocates memory and silently returns the original values if allocation fails.
- Link-frequency fallback from pixel rate logs warnings and may be inaccurate; drivers should prefer explicit `V4L2_CID_LINK_FREQ` or media-bus config values.
- Sensor clock legacy behavior differs between OF and non-OF devices, so changing the fixed-clock fallback can affect old board-file based drivers.

## Test/Build Signals

- Build signal: `v4l2-common.o` is part of `videodev.o` when `CONFIG_VIDEO_DEV` is enabled, with media-controller-specific exports compiled only under `CONFIG_MEDIA_CONTROLLER`.
- Unit-style runtime signal: format helpers should return expected `bytesperline`, `sizeimage`, and plane counts for single-plane, multiplanar, subsampled, packed, and tiled formats.
- Camera pipeline signal: link-frequency bitmap creation should reject missing firmware frequencies, report no matches, and set bits for matched driver-supported rates.
- Clock signal: sensor drivers should probe with a real clock, an optional absent clock plus valid `clock-frequency`, and invalid zero or unreadable clock-frequency cases.
