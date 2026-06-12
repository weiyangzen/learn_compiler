# Research: sources/linux/include/uapi/linux/media/raspberrypi/pisp_common.h

## Purpose
This header defines common Raspberry Pi ISP image-format encodings and packed configuration blocks reused by front-end and back-end PiSP control structures. The leading source comment describes: RP1 PiSP common definitions..

## Important APIs/Data Structures
Exported structs include `pisp_image_format_config`, `pisp_bla_config`, `pisp_wbg_config`, `pisp_compress_config`, `pisp_decompress_config`, `pisp_axi_config`. Named enums include `pisp_bayer_order`, `pisp_image_format`, `pisp_axi_flags`. The header exports 1 object-like macros and 20 function-like helper macros; dominant macro families are `PISP_WALLPAPER` (1). Representative macros: `PISP_IMAGE_FORMAT_BPS_8(fmt)` = `\`, `PISP_IMAGE_FORMAT_BPS_10(fmt)` = `\`, `PISP_IMAGE_FORMAT_BPS_12(fmt)` = `\`, `PISP_IMAGE_FORMAT_BPS_16(fmt)` = `\`, `PISP_IMAGE_FORMAT_BPS(fmt)` = `\`, `PISP_IMAGE_FORMAT_SHIFT(fmt)` = `\`, `PISP_IMAGE_FORMAT_THREE_CHANNEL(fmt)` = `\`, `PISP_IMAGE_FORMAT_SINGLE_CHANNEL(fmt)` = `\`, `PISP_IMAGE_FORMAT_COMPRESSED(fmt)` = `\`, `PISP_IMAGE_FORMAT_SAMPLING_444(fmt)` = `\`, plus 2 more. Function-like helpers include `PISP_IMAGE_FORMAT_BPS_8(fmt)`, `PISP_IMAGE_FORMAT_BPS_10(fmt)`, `PISP_IMAGE_FORMAT_BPS_12(fmt)`, `PISP_IMAGE_FORMAT_BPS_16(fmt)`, `PISP_IMAGE_FORMAT_BPS(fmt)`, `PISP_IMAGE_FORMAT_SHIFT(fmt)`, `PISP_IMAGE_FORMAT_THREE_CHANNEL(fmt)`, `PISP_IMAGE_FORMAT_SINGLE_CHANNEL(fmt)`, plus 12 more.

## Control Flow
There is no executable control flow. Camera control flow is represented declaratively: enable and dirty masks select ISP blocks, packed config structs carry block parameters, and buffer/tile descriptors tell the driver which hardware stages and memory regions to program.

## Dependencies
It includes `<linux/types.h>`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include V4L2/media drivers, user-space camera pipelines, and buffer/parameter queues that exchange packed ISP configuration or statistics blocks. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Packed structure layout, padding bytes, LUT sizes, and bitfield-style enable masks are ABI: reordering members or changing enum values can corrupt camera pipeline configuration. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include V4L2/media driver builds, userspace camera stack compilation, and size/offset checks for packed structs exchanged through parameter buffers. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/media/raspberrypi/pisp_common.h_research.md`; no checklist state is modified.
