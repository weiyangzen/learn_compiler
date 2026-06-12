# Research: sources/linux/include/uapi/linux/media/raspberrypi/pisp_be_config.h

## Purpose
This header defines the Raspberry Pi ISP back-end configuration ABI: image input/output setup, Bayer/RGB processing blocks, tiling metadata, buffer descriptors, and dirty/enable flags shared between user space and the PiSP back-end driver. The leading source comment describes: PiSP Back End configuration definitions..

## Important APIs/Data Structures
Exported structs include `pisp_be_global_config`, `pisp_be_input_buffer_config`, `pisp_be_dpc_config`, `pisp_be_geq_config`, `pisp_be_tdn_input_buffer_config`, `pisp_be_tdn_config`, `pisp_be_tdn_output_buffer_config`, `pisp_be_sdn_config`, `pisp_be_stitch_input_buffer_config`, `pisp_be_stitch_config`, `pisp_be_stitch_output_buffer_config`, `pisp_be_cdn_config`, plus 26 more. Named enums include `pisp_be_bayer_enable`, `pisp_be_rgb_enable`, `pisp_be_dirty`, `pisp_be_transform`, `pisp_tile_edge`. The header exports 30 object-like macros and 4 function-like helper macros; dominant macro families are `PISP_BE` (19), `PISP_BACK` (11). Representative macros: `PISP_BACK_END_INPUT_ALIGN` = `4u`, `PISP_BACK_END_COMPRESSED_ALIGN` = `8u`, `PISP_BACK_END_OUTPUT_MIN_ALIGN` = `16u`, `PISP_BACK_END_OUTPUT_MAX_ALIGN` = `64u`, `PISP_BACK_END_MIN_TILE_WIDTH` = `16u`, `PISP_BACK_END_MIN_TILE_HEIGHT` = `16u`, `PISP_BACK_END_MAX_TILE_WIDTH` = `65536u`, `PISP_BACK_END_MAX_TILE_HEIGHT` = `65536u`, `PISP_BACK_END_NUM_OUTPUTS` = `2`, `PISP_BACK_END_HOG_OUTPUT` = `1`, plus 2 more. Function-like helpers include `PISP_BE_RGB_ENABLE_CSC(i)`, `PISP_BE_RGB_ENABLE_DOWNSCALE(i)`, `PISP_BE_RGB_ENABLE_RESAMPLE(i)`, `PISP_BE_RGB_ENABLE_OUTPUT(i)`.

## Control Flow
There is no executable control flow. Camera control flow is represented declaratively: enable and dirty masks select ISP blocks, packed config structs carry block parameters, and buffer/tile descriptors tell the driver which hardware stages and memory regions to program.

## Dependencies
It includes `<linux/types.h>`, `"pisp_common.h"`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include V4L2/media drivers, user-space camera pipelines, and buffer/parameter queues that exchange packed ISP configuration or statistics blocks. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Packed structure layout, padding bytes, LUT sizes, and bitfield-style enable masks are ABI: reordering members or changing enum values can corrupt camera pipeline configuration. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include V4L2/media driver builds, userspace camera stack compilation, and size/offset checks for packed structs exchanged through parameter buffers. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/media/raspberrypi/pisp_be_config.h_research.md`; no checklist state is modified.
