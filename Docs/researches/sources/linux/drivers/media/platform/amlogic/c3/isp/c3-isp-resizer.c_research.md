# Research: sources/linux/drivers/media/platform/amlogic/c3/isp/c3-isp-resizer.c

## Purpose

This file implements the three C3 ISP resizer V4L2 subdevices. Each resizer receives one ISP core source pad, supports crop and compose selection on the sink pad, optionally programs the PPS scaler for YUV formats, routes raw or core output data into the selected display path, and forwards streaming between capture devices and the ISP core.

## Important APIs/Data Structures

- `struct c3_isp_rsz_format_info` maps supported RAW16 and YUV10 media bus codes to valid resizer pads and raw/YUV classification.
- `struct c3_isp_pps_io_size` carries the intermediate size inputs used to calculate PPS horizontal and vertical scaler steps.
- `c3_isp_pps_lut` is the fixed 33-entry, four-tap coefficient table written to luma and chroma scaler coefficient registers.
- `c3_isp_rsz_register()` registers each `c3-isp-resizer%u` subdevice with sink/source pads and scaler entity function.
- `c3_isp_resizers_register()` instantiates all resizers and connects them logically to consecutive ISP core video source pads.

## Control Flow

- Format setup clamps sink dimensions, initializes crop and compose rectangles, mirrors sink format to source format, and uses compose size as the output dimensions.
- Selection setup allows crop within sink bounds and compose scaling within crop bounds, aligning width and height to even values and updating source pad dimensions.
- `c3_isp_rsz_enable_streams()` starts the local hardware path, applies initial params and stats pre-configuration, then enables the upstream core stream.
- `c3_isp_rsz_start()` chooses MIPI output for raw formats or ISP core output for YUV formats, programs input size, crop window, output size, optional PPS scaler, and top-level path enable.
- `c3_isp_rsz_stop()` disables the top-level path, crop, and PPS scaler, then stream disable propagates upstream.

## Dependencies

- Uses V4L2 subdev pad format and selection APIs for crop/compose.
- Depends on `c3-isp-regs.h` display, path, and PPS register macros.
- Calls `c3_isp_params_pre_cfg()` and `c3_isp_stats_pre_cfg()` from sibling metadata paths before enabling the ISP core stream.
- Uses `struct c3_isp_resizer`, resizer IDs, pad constants, and image size limits from `c3-isp-common.h`.

## Integration Points

- Each resizer source pad is linked to a matching capture video node by `c3-isp-dev.c`.
- Each resizer sink pad is linked from a corresponding ISP core video source pad; stream enable is forwarded to `isp->core.sd`.
- Raw-format paths select MIPI output directly, while non-raw paths select ISP core output and enable scaling logic.
- Userspace controls crop/scale behavior through subdev selection ioctls before starting capture.

## Risks

- PPS scaling calculations perform integer division by compose dimensions; format and selection validation must keep output width and height nonzero.
- The `rsz_find_format_by_code()` result is dereferenced in source formatting and start paths, so invalid state would crash.
- Scaling constraints are encoded manually with several hardware-specific cases for resizer 2 versus the other resizers; edge sizes near maximum width are riskier than 1:1 paths.
- Starting a resizer also pre-configures params and stats, so failures or missing buffers there can affect first-frame metadata behavior even though the resizer stream succeeds.

## Test/Build Signals

- Build signal: all three resizer instances should compile against V4L2 subdev state selection APIs and the ISP register header.
- Media graph signal: `media-ctl -p` should show `c3-isp-resizer0`, `1`, and `2` with sink/source pads linked between core and capture nodes.
- Format signal: RAW16 and YUV10 enumeration should work on both pads, with source size following compose size.
- Runtime signal: 1:1 YUV streams should leave PPS disabled, downscaled YUV streams should program PPS coefficients and phase steps, and raw streams should route MIPI output without scaler programming.
