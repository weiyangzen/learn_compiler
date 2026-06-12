# Research: sources/linux/drivers/media/platform/rockchip/rkisp1/rkisp1-resizer.c

## Purpose

`rkisp1-resizer.c` implements the V4L2 subdevices for the RKISP1 mainpath and selfpath resizers. It negotiates media-bus formats, crop rectangles, source dimensions, YUV subsampling conversion, and hardware scaling state. It also controls the optional dual-crop block that sits before the resizer paths.

The file exposes scaler subdevices in the media graph and translates active pad state into register programming when streaming starts or stops.

## Important APIs/Data Structures

- `struct rkisp1_rsz_yuv_mbus_info` maps supported YUV media-bus codes to chroma horizontal and vertical divisors.
- `rkisp1_rsz_yuv_src_formats[]` supports YUV422 (`MEDIA_BUS_FMT_YUYV8_2X8`) and YUV420 (`MEDIA_BUS_FMT_YUYV8_1_5X8`) sizing semantics.
- `enum rkisp1_shadow_regs_when` selects synchronous versus asynchronous shadow register updates.
- `struct rkisp1_rsz_config` holds per-path constraints and dual-crop register addresses/masks.
- `rkisp1_rsz_config_mp` and `rkisp1_rsz_config_sp` define mainpath and selfpath limits and dual-crop register bindings.
- V4L2 subdev operations are registered through `rkisp1_rsz_pad_ops`, `rkisp1_rsz_video_ops`, `rkisp1_rsz_ops`, and `rkisp1_rsz_internal_ops`.
- Public registration entry points are `rkisp1_resizer_devs_register()` and `rkisp1_resizer_devs_unregister()`.

## Control Flow

- Device registration iterates over `rkisp1_path_count(rkisp1)`, initializes each `struct rkisp1_resizer`, assigns its ID, chooses MRSZ or SRSZ register base, initializes a V4L2 subdev, and registers a two-pad media entity.
- Initial pad state defaults both sink and source to `RKISP1_DEFAULT_WIDTH` by `RKISP1_DEFAULT_HEIGHT`, YUYV8 4:2:2, sRGB color metadata, and a full-frame sink crop.
- Format enumeration exposes capture-compatible source-pad codes. Sink-pad enumeration is constrained for selfpath to YUYV8 4:2:2, while mainpath enumerates ISP source formats.
- Sink format setting validates media-bus code, clamps dimensions to ISP limits, normalizes colorimetry for YUV versus Bayer, propagates color metadata to the source pad, and recalculates the sink crop.
- Source format setting allows YUV output code changes when the sink is YUV and the requested code is supported, then clamps output dimensions to the path's resizer limits.
- Crop selection is available only on the sink pad. Cropping is disabled for mainpath Bayer raw output and for devices without the `DUAL_CROP` feature.
- On stream enable, `rkisp1_rsz_s_stream()` locks active state, configures scaling with `rkisp1_rsz_config()`, then configures dual crop if available. If the other path is already streaming, it switches to asynchronous shadow updates.
- On stream disable, the dual-crop and resizer blocks are disabled asynchronously.
- Scaling register programming sets zero phases, writes a linear interpolation LUT, computes luma and chroma ratios separately, sets up/down scaling bits, writes scale registers, and triggers shadow update.

## Dependencies

- Depends on `rkisp1-common.h` for RKISP1 device structures, feature checks, path IDs, media-bus format lookup, crop adjustment, capture format enumeration, and register access.
- Depends on V4L2 subdev state helpers for pad formats and crop rectangles.
- Depends on media controller entity/pad APIs and V4L2 subdev registration/cleanup APIs.
- Uses register macros from `rkisp1-regs.h` for dual crop and resizer register offsets and control bits.

## Integration Points

- The resizer subdevices connect the ISP source side to capture devices in the media graph.
- Source-pad format enumeration delegates to the matching capture device through `rkisp1_cap_enum_mbus_codes()`, keeping scaler output compatible with capture.
- Stream state coordinates with `rkisp1->capture_devs[rsz->id ^ 1]` so dual-path streaming uses asynchronous updates when another path is active.
- Hardware feature flags `SELF_PATH` and `DUAL_CROP` change available devices and crop behavior.
- Register writes affect the MRSZ or SRSZ hardware block depending on path ID.

## Risks

- Resizer ratio calculation uses `(len - 1)` terms, so dimension clamping must prevent invalid one-pixel values. The configured minimum widths and heights are important safety constraints.
- YUV subsampling conversion depends on correct luma/chroma divisor mapping. Unsupported or inconsistent media-bus codes would break chroma ratio calculation.
- Dual-crop changes are shared through one control register with per-path mode bits. Incorrect masking can disturb the other path.
- Mainpath Bayer raw crop is intentionally disabled; allowing crop there could produce invalid raw data alignment.
- Shadow update timing differs when one or both paths are streaming. Using synchronous updates while another path is active can disrupt active hardware state.

## Test/Build Signals

- Compile coverage verifies V4L2 subdev API usage, path constants, feature flags, and register macros.
- Media graph inspection should show mainpath and, when supported, selfpath resizer entities with one sink and one source pad.
- V4L2 subdev format tests should verify selfpath sink format restriction, source YUV420/YUV422 conversion, Bayer handling on mainpath, dimension clamping, and crop bounds.
- Runtime validation should include no-scale pass-through, luma-only dimension changes, chroma-only subsampling changes, dual-crop enable/disable, and simultaneous mainpath/selfpath streaming.
- Debug logs from the file report crop and scale transitions, which are useful when correlating pad state with hardware output.
