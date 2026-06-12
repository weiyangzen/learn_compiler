# Research: sources/linux/include/uapi/linux/media/raspberrypi/pisp_fe_statistics.h

## Purpose
This header defines the packed statistics payloads emitted by the Raspberry Pi ISP front end for AGC, AWB, CDAF, and floating-zone measurement blocks. The leading source comment describes: RP1 PiSP Front End statistics definitions.

## Important APIs/Data Structures
Exported structs include `pisp_agc_statistics_zone`, `pisp_agc_statistics`, `pisp_awb_statistics_zone`, `pisp_awb_statistics`, `pisp_cdaf_statistics`, `pisp_statistics`. The header exports 9 object-like macros and 0 function-like helper macros; dominant macro families are `PISP_AGC` (4), `PISP_AWB` (2), `PISP_CDAF` (2), `PISP_FLOATING` (1). Representative macros: `PISP_FLOATING_STATS_NUM_ZONES` = `4`, `PISP_AGC_STATS_NUM_BINS` = `1024`, `PISP_AGC_STATS_SIZE` = `16`, `PISP_AGC_STATS_NUM_ZONES` = `(PISP_AGC_STATS_SIZE * PISP_AGC_STATS_SIZE)`, `PISP_AGC_STATS_NUM_ROW_SUMS` = `512`, `PISP_AWB_STATS_SIZE` = `32`, `PISP_AWB_STATS_NUM_ZONES` = `(PISP_AWB_STATS_SIZE * PISP_AWB_STATS_SIZE)`, `PISP_CDAF_STATS_SIZE` = `8`, `PISP_CDAF_STATS_NUM_FOMS` = `(PISP_CDAF_STATS_SIZE * PISP_CDAF_STATS_SIZE)`.

## Control Flow
There is no executable control flow. Camera control flow is represented declaratively: enable and dirty masks select ISP blocks, packed config structs carry block parameters, and buffer/tile descriptors tell the driver which hardware stages and memory regions to program.

## Dependencies
It includes `<linux/types.h>`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include V4L2/media drivers, user-space camera pipelines, and buffer/parameter queues that exchange packed ISP configuration or statistics blocks. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Packed structure layout, padding bytes, LUT sizes, and bitfield-style enable masks are ABI: reordering members or changing enum values can corrupt camera pipeline configuration. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include V4L2/media driver builds, userspace camera stack compilation, and size/offset checks for packed structs exchanged through parameter buffers. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/media/raspberrypi/pisp_fe_statistics.h_research.md`; no checklist state is modified.
