# Research: sources/linux/drivers/gpu/drm/imx/dc/dc-pe.h

## Purpose
This header declares the i.MX8 DC Pixel Engine model, link IDs, layer blend modes, component structures, and public helper APIs for pixel-engine subblocks.

## Important APIs/Data Structures
- Link ID enum for constant frames, fetch units, and layer blends.
- Layer blend and PEC clock enums.
- Structures: `dc_cf`, `dc_ed`, `dc_lb`, and aggregate `dc_pe`.
- Constants for shadow enable, PEC clock mask, display fetch-unit count, and layerblend count.
- Public APIs for constant frame, external destination, and layer blend operations.

## Control Flow
Subdevice drivers implement the declared helpers, pixel-engine runtime resume initializes all blocks, and CRTC/plane code calls helpers to construct the display pipeline.

## Dependencies
- Linux clock, device, and regmap types.
- `dc-de.h` for display count.

## Integration Points
- `dc-crtc.c` configures constant frames and external destinations through these APIs.
- `dc-plane.c` programs layerblend routing and external destination source selection.
- `dc-drv.h` embeds pixel-engine subdevice pointers in the aggregate DRM device.

## Risks
- Link IDs are hardware routing ABI; incorrect values break pixel pipeline connections.
- Fixed counts constrain the supported topology.
- Helper declarations expose raw component pointers, so caller ordering and runtime PM state matter.

## Test/Build Signals
- Compile-time coverage catches helper signature drift.
- Runtime display enable and plane update validate routing IDs and subdevice initialization.
