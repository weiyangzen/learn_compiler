# Research: sources/linux/drivers/media/platform/xilinx/xilinx-vip.c

## Purpose
This source implements shared helpers for Xilinx Video IP drivers: format lookup, device-tree format parsing, register bit operations, resource initialization, and generic V4L2 subdevice enumeration helpers.

## Important APIs/data structures
The core table is `xvip_video_formats[]`, mapping Xilinx VIP format codes, component width, optional CFA pattern, media bus code, bytes per pixel, and memory fourcc. Exported APIs include `xvip_get_format_by_code`, `xvip_get_format_by_fourcc`, `xvip_of_get_format`, `xvip_set_format_size`, `xvip_clr_or_set`, `xvip_clr_and_set`, `xvip_init_resources`, `xvip_cleanup_resources`, `xvip_enum_mbus_code`, and `xvip_enum_frame_size`.

## Control flow
Format helpers linearly scan the static format table and either return a matching entry or an error/default. OF parsing reads `xlnx,video-format`, `xlnx,video-width`, and optionally `xlnx,cfa-pattern`. Resource init maps register BAR 0, obtains the default clock, and prepares/enables it. Enumeration callbacks reject active-format enumeration, validate index/code, and report either broad sink-size limits or fixed source dimensions.

## Dependencies
The file depends on clock, OF, platform resource, V4L2 subdev state, and `dt-bindings/media/xilinx-vip.h`. It exports symbols for other Xilinx media modules.

## Integration points
TPG uses OF format parsing, frame-size clamping, register helpers, resource management, and enumeration helpers. VTC uses resource management and version logging. DMA uses fourcc and bus-code format lookup.

## Risks
Unsupported fourcc falls back to the first table entry, which is convenient but can mask userspace mistakes. `xvip_init_resources()` enables the clock but does not unwind `clk_prepare_enable()` failure beyond returning the error, so callers must follow the normal cleanup contract only after success. Generic enum helpers only fit fixed-format, two-pad style subdevices.

## Test/build signals
Build coverage requires Xilinx modules linking against exported symbols. Runtime signals include valid DT format properties, expected default/fallback formats, successful MMIO mapping and clock enable, and correct `VIDIOC_SUBDEV_ENUM_*` behavior.
