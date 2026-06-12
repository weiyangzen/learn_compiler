# Research: sources/linux/drivers/media/platform/arm/mali-c55/mali-c55-isp.c

## Purpose
`mali-c55-isp.c` implements the central ISP V4L2 subdevice. It negotiates ISP sink/source media-bus formats, crop selection, stream start/stop, frame-sync events, capabilities control, and registration of the ISP media entity.

## Important APIs/Data Structures
- `mali_c55_isp_fmts[]` defines supported 20-bit Bayer and RGB input formats, shifted 16-bit bypass output codes, Bayer order values, and bypass flags.
- Format lookup APIs are `mali_c55_isp_get_mbus_config_by_index()`, `mali_c55_isp_get_mbus_config_by_code()`, and `mali_c55_isp_get_mbus_config_by_shifted_code()`.
- Pad operations implement media-bus code/frame-size enumeration, get/set format, crop get/set, and stream enable/disable.
- `mali_c55_isp_queue_event_sof()` queues `V4L2_EVENT_FRAME_SYNC`.
- Registration uses `mali_c55_register_isp()` and `mali_c55_unregister_isp()`.

## Control Flow
Initialization sets the sink to a default raw Bayer format, processed source to RGB121212, bypass source to the sink format, stats/params pads to metadata fixed, and the crop to full frame. Set-format is only allowed on the video sink; it clamps dimensions, validates code, resets crop, propagates processed source size, and mirrors bypass source code/size. Crop selection affects only the processed source size.

When streams are enabled, the ISP records the remote source pad, resets frame sequence, initializes and writes ISP config through the params subsystem, requests safe start, waits for mode status, then enables the upstream source stream. Disable streams turns off the upstream source and safe-stops the ISP.

## Dependencies
The file depends on Mali-C55 config UAPI headers, V4L2 subdev/event/control/MC helpers, iopoll, property APIs, and register/context helpers from the common and register headers.

## Integration Points
- Core creates media links to TPG/sensor, resizers, stats, and params pads.
- Params code queries ISP state during startup through `mali_c55_params_init_isp_config()`.
- Core ISR calls `mali_c55_isp_queue_event_sof()` on ISP start interrupts.
- Resizer code uses the exported format lookup helpers for bypass and shifted raw code handling.
- The read-only capabilities control exposes `mali_c55->capabilities` through `V4L2_CID_MALI_C55_CAPABILITIES`.

## Risks
- The checked snapshot contains duplicated statements in `mali_c55_isp_set_fmt()` and `mali_c55_isp_init_state()`; the duplicate `return` is harmless after cleanup but as shown can make control flow misleading, while the repeated assignment line may be a syntax issue depending on exact text.
- `mali_c55_isp_enable_streams()` assumes `media_pad_remote_pad_unique()` succeeds and immediately dereferences `isp->remote_src`.
- Only one upstream stream is supported despite V4L2 stream masks.
- Source pad format is fixed for processed output, so userspace must use the resizer to request YUV conversion or output resizing.
- Safe-start/stop depend on hardware mode status polling; timeout handling stops the ISP but leaves upstream source untouched if failure occurs before source enable.

## Test/Build Signals
No build was run for this report. Compile should validate duplicated lines and UAPI availability. Runtime tests should verify format enumeration, sink format propagation, crop propagation, capabilities control readback, frame-sync event subscription, TPG and external sensor stream enable/disable, and safe-start timeout behavior.
