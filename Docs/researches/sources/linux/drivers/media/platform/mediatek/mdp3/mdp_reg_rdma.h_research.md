# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mdp_reg_rdma.h

## Purpose
Defines the MDP3 RDMA register map and masks for source DMA setup, reset, memory format, clipping, offsets, QoS/ultra thresholds, monitor status, base addresses, and UFO decode length addresses.

## Important APIs/Data Structures
Important constants include `MDP_RDMA_EN`, `MDP_RDMA_RESET`, `MDP_RDMA_CON`, `MDP_RDMA_GMCIF_CON`, `MDP_RDMA_SRC_CON`, size/clip/offset registers, transform and DMA buffer control registers, `MDP_RDMA_MON_STA_1`, source base/end registers, and UFO decode length registers. Each has a matching mask.

## Control Flow
No executable flow exists. RDMA component ops reset/poll, configure frame-level color/address/pitch/QoS data, write sub-frame offsets and clip sizes, wait EOF, and disable RDMA.

## Dependencies
No includes; pure register constants.

## Integration Points
Included by `mtk-mdp3-comp.c`; CMDQ macros use these offsets for RDMA blocks across MT8183/MT8195-style platforms.

## Risks
RDMA is the source DMA boundary, so address, end, pitch, 10-bit, UFO, and threshold masks are critical. Wrong values can cause memory faults, corrupt reads, or command timeouts.

## Test/Build Signals
Runtime coverage includes multiple input formats, 10-bit/UFO paths, sub-frame tiling, EOF events, and DMA fault handling.
