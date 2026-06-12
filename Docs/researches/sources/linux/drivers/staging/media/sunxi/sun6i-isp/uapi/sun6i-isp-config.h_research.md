# Research: sources/linux/drivers/staging/media/sunxi/sun6i-isp/uapi/sun6i-isp-config.h

## Purpose
Defines the user-kernel configuration payload for Allwinner A31 ISP parameters exposed as a V4L2 metadata format.

## Important APIs/Data Structures
`V4L2_META_FMT_SUN6I_ISP_PARAMS` declares the fourcc for parameter metadata buffers. `SUN6I_ISP_MODULE_BAYER` and `SUN6I_ISP_MODULE_BDNF` are module-used flags. `struct sun6i_isp_params_config_bayer` carries per-color offsets and gains. `struct sun6i_isp_params_config_bdnf` carries distance thresholds and G/RB coefficient arrays. `struct sun6i_isp_params_config` wraps the module mask and per-module payloads.

## Control Flow
Userspace fills a metadata buffer with `struct sun6i_isp_params_config`, sets `modules_used` to identify valid sub-blocks, and queues it to the ISP parameter path. Kernel code then consumes the selected Bayer and BDNF values and writes them to the ISP registers.

## Dependencies
Depends on UAPI-safe Linux integer types from `<linux/types.h>` and the V4L2 fourcc macro being available to userspace/kernel consumers.

## Integration Points
This is the ABI bridge between userspace ISP tuning and the sun6i ISP parameter engine. Its fields correspond to Bayer offset/gain and BDNF register groups in `sun6i_isp_reg.h`.

## Risks
As a UAPI header, structure layout and field sizes are effectively stable once exposed. There is no explicit version field, so extensions must preserve layout compatibility. Callers must validate coefficient ranges before programming hardware because the UAPI types are wider than some register fields.

## Test/Build Signals
Build signals are userspace/kernel compilation against the same fourcc and structure definitions. Runtime signals are successful metadata queueing with `V4L2_META_FMT_SUN6I_ISP_PARAMS` and visible tuning effects when module bits are set.
