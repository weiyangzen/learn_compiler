# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_hgo.c

## Purpose
This file implements the VSP1 HGO one-dimensional histogram generator. It configures the HGO statistics window/downscale mode and reads 64-bin or 256-bin histogram metadata into queued buffers at frame end.

## Important APIs/data structures
- `struct vsp1_hgo` embeds the shared histogram wrapper plus controls for maximum-RGB mode and number of bins.
- `HGO_DATA_SIZE` reserves enough metadata storage for the largest 256-bin output.
- `vsp1_hgo_frame_end()` reads HGO result registers into a metadata buffer.
- Controls `V4L2_CID_VSP1_HGO_MAX_RGB` and `V4L2_CID_VSP1_HGO_NUM_BINS` select layout-affecting readout modes.
- `hgo_configure_stream()` writes reset, offset, size, and mode registers.

## Control flow
Create initializes the common histogram node and controls. Stream configuration reads crop/compose rectangles and current control values, resets HGO counters, programs the window, and computes horizontal/vertical downscale ratios. At frame end, one queued metadata buffer is filled with max/min, sums, and histogram bins according to the active mode, then completed through the shared histogram helper.

## Dependencies
It depends on VSP1 core, display-list APIs, and shared histogram infrastructure. It uses V4L2 controls, media-bus formats, videobuf2 vmalloc-compatible metadata buffers, and HGO register macros.

## Integration points
`vsp1_drv.c` creates HGO only for UAPI-capable devices with the HGO feature. The common pipeline frame-end path calls `vsp1_hgo_frame_end()` for histogram readout. The HGO metadata video node is created by `vsp1_histogram_init()`.

## Risks
Changing `max_rgb` or `num_bins` changes metadata layout, so controls are flagged `MODIFY_LAYOUT`. Gen2 hardware only gets the max-RGB control while gen3+ also exposes bin count. The 256-bin path uses indexed extended histogram reads and must not race with hardware updating the same registers.

## Test/build signals
Build signals include HGO metadata format constants and register macros resolving. Runtime signals include HGO video metadata node registration, valid 64/256-bin payload sizes, frame-end buffer completion, and correct mode bits in display-list programming.
