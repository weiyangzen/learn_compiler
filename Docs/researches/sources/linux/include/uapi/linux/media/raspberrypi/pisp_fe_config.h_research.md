# Research: sources/linux/include/uapi/linux/media/raspberrypi/pisp_fe_config.h

## Purpose
This header defines the Raspberry Pi ISP front-end configuration ABI for input/output AXI paths, crop/downscale/compress branches, statistics collection, and front-end processing controls. The leading source comment describes: RP1 PiSP Front End Driver Configuration structures.

## Important APIs/Data Structures
Exported structs include `pisp_fe_global_config`, `pisp_fe_input_axi_config`, `pisp_fe_output_axi_config`, `pisp_fe_input_config`, `pisp_fe_output_config`, `pisp_fe_input_buffer_config`, `pisp_fe_decompand_config`, `pisp_fe_dpc_config`, `pisp_fe_lsc_config`, `pisp_fe_rgby_config`, `pisp_fe_agc_stats_config`, `pisp_fe_awb_stats_config`, plus 9 more. Named enums include `pisp_fe_enable`, `pisp_fe_dirty`, `pisp_fe_downscale_flags`. The header exports 6 object-like macros and 4 function-like helper macros; dominant macro families are `PISP_FE` (6). Representative macros: `PISP_FE_NUM_OUTPUTS` = `2`, `PISP_FE_ENABLE_CROP(i)` = `(PISP_FE_ENABLE_CROP0 << (4 * (i)))`, `PISP_FE_ENABLE_DOWNSCALE(i)` = `(PISP_FE_ENABLE_DOWNSCALE0 << (4 * (i)))`, `PISP_FE_ENABLE_COMPRESS(i)` = `(PISP_FE_ENABLE_COMPRESS0 << (4 * (i)))`, `PISP_FE_ENABLE_OUTPUT(i)` = `(PISP_FE_ENABLE_OUTPUT0 << (4 * (i)))`, `PISP_FE_DECOMPAND_LUT_SIZE` = `65`, `PISP_FE_DPC_FLAG_FOLDBACK` = `1`, `PISP_FE_DPC_FLAG_VFLAG` = `2`, `PISP_FE_LSC_LUT_SIZE` = `16`, `PISP_FE_CDAF_NUM_WEIGHTS` = `8`. Function-like helpers include `PISP_FE_ENABLE_CROP(i)`, `PISP_FE_ENABLE_DOWNSCALE(i)`, `PISP_FE_ENABLE_COMPRESS(i)`, `PISP_FE_ENABLE_OUTPUT(i)`.

## Control Flow
There is no executable control flow. Camera control flow is represented declaratively: enable and dirty masks select ISP blocks, packed config structs carry block parameters, and buffer/tile descriptors tell the driver which hardware stages and memory regions to program.

## Dependencies
It includes `<linux/types.h>`, `"pisp_common.h"`, `"pisp_fe_statistics.h"`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include V4L2/media drivers, user-space camera pipelines, and buffer/parameter queues that exchange packed ISP configuration or statistics blocks. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Packed structure layout, padding bytes, LUT sizes, and bitfield-style enable masks are ABI: reordering members or changing enum values can corrupt camera pipeline configuration. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include V4L2/media driver builds, userspace camera stack compilation, and size/offset checks for packed structs exchanged through parameter buffers. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/media/raspberrypi/pisp_fe_config.h_research.md`; no checklist state is modified.
