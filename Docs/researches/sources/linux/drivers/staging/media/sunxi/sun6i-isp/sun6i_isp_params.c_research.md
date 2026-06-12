# Research: sources/linux/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp_params.c

## Purpose
This file implements the Sun6i ISP parameters metadata-output node and load-table configuration path. It accepts userspace ISP module configuration buffers, applies default/base settings, queues parameter updates, and completes them when hardware loads the parameter table.

## Important APIs/Data Structures
Important data includes `sun6i_isp_params_config_default`, `struct sun6i_isp_params_config` from `uapi/sun6i-isp-config.h`, and `struct sun6i_isp_params_state`. Public functions are `sun6i_isp_params_configure()`, state update/complete helpers, setup, and cleanup.

## Control Flow
`sun6i_isp_params_configure()` writes base AE/OB/WB defaults and applies default module configuration once. Queued meta-output buffers are mapped with `vb2_plane_vaddr()`, interpreted as `struct sun6i_isp_params_config`, and written into the ISP load table. When PARA_LOAD fires, the pending parameter buffer is completed with a timestamp and sequence number for the next frame. Streaming the params queue only drives state updates when capture is also streaming.

## Dependencies
It depends on V4L2 meta-output ioctls, vb2 vmalloc memory, local register macros, the ISP config uAPI header, and shared state from capture/core.

## Integration Points
The params video node links immutably into the proc subdev params sink pad. `sun6i_isp.c` calls params state update/complete from global state handling, and `sun6i_isp_proc.c` calls `sun6i_isp_params_configure()` on stream start.

## Risks
Userspace configuration buffers are trusted after size validation; semantic range validation is minimal in this file. Only BDNF and Bayer module configuration paths are implemented here, while TODO notes broader uAPI/statistics work. Default configuration is applied only once per driver state.

## Test/Build Signals
Runtime signals include a registered `sun6i-isp-params` meta-output node, `V4L2_META_FMT_SUN6I_ISP_PARAMS` format, accepted vmalloc/userptr/dmabuf buffers, and parameter buffers completing with sequence `capture.sequence + 1`.
