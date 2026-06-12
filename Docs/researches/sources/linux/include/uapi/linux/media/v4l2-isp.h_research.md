# Research: sources/linux/include/uapi/linux/media/v4l2-isp.h

## Purpose
This header defines a generic V4L2 ISP parameter-buffer container made of versioned block headers and driver-specific block payloads. The leading source comment describes: Video4Linux2 generic ISP parameters and statistics support Author: Jacopo Mondi <jacopo.mondi@ideasonboard.com>.

## Important APIs/Data Structures
Exported structs include `v4l2_isp_params_block_header`, `v4l2_isp_params_buffer`. Named enums include `v4l2_isp_params_version`. The header exports 2 object-like macros and 1 function-like helper macros; dominant macro families are `V4L2_ISP` (2). Representative macros: `V4L2_ISP_PARAMS_FL_BLOCK_DISABLE` = `(1U << 0)`, `V4L2_ISP_PARAMS_FL_BLOCK_ENABLE` = `(1U << 1)`, `V4L2_ISP_PARAMS_FL_DRIVER_FLAGS(n)` = `((n) + 8)`. Function-like helpers include `V4L2_ISP_PARAMS_FL_DRIVER_FLAGS(n)`.

## Control Flow
There is no executable control flow. Camera control flow is represented declaratively: enable and dirty masks select ISP blocks, packed config structs carry block parameters, and buffer/tile descriptors tell the driver which hardware stages and memory regions to program.

## Dependencies
It includes `<linux/stddef.h>`, `<linux/types.h>`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include V4L2/media drivers, user-space camera pipelines, and buffer/parameter queues that exchange packed ISP configuration or statistics blocks. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Packed structure layout, padding bytes, LUT sizes, and bitfield-style enable masks are ABI: reordering members or changing enum values can corrupt camera pipeline configuration. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include V4L2/media driver builds, userspace camera stack compilation, and size/offset checks for packed structs exchanged through parameter buffers. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/media/v4l2-isp.h_research.md`; no checklist state is modified.
