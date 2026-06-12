# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_hgt.c

## Purpose
This file implements the VSP1 HGT two-dimensional hue histogram generator. It validates hue-area controls, configures the HGT measurement window and downscale mode, and reads hue histogram metadata at frame end.

## Important APIs/data structures
- `struct vsp1_hgt` embeds the shared histogram wrapper, a control handler, and twelve hue boundary values for six areas.
- `HGT_DATA_SIZE` covers max/min, sum, and 6 by 32 histogram bins.
- `vsp1_hgt_frame_end()` reads HGT result registers into the queued metadata buffer.
- `hgt_hue_areas_try_ctrl()` enforces hardware ordering constraints for hue boundaries.
- `hgt_configure_stream()` writes reset, offset, size, hue-area, and mode registers.

## Control flow
Create initializes the common histogram node and hue-area control, then applies default control values. Control validation rejects invalid boundary sequences before storing them. Stream configuration programs crop/compose-derived region and ratios plus hue boundaries. Frame-end readout copies fixed-size HGT data and completes the buffer.

## Dependencies
It depends on VSP1 core, display-list APIs, and shared histogram infrastructure. It uses V4L2 controls, AHSV media-bus format, vmalloc metadata buffers, and HGT register definitions.

## Integration points
`vsp1_drv.c` creates HGT only for UAPI devices with the HGT feature. Media graph users connect HGT as a statistics tap. Pipeline frame-end handling calls the HGT readout function.

## Risks
Hue-area ordering has wrap-around semantics around area 0; validation mistakes can program invalid hardware ranges. Metadata size is fixed to the HGT layout, so any hardware layout change must update both size and readout loops. Readout must occur at frame end before counters are reset for the next frame.

## Test/build signals
Build signals include HGT control/register/meta constants resolving. Runtime signals include successful hue-area control validation, AHSV-only format negotiation, fixed-size metadata payloads, and complete histogram buffers per frame.
