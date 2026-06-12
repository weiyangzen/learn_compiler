# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_brx.c

## Purpose
This file implements the VSP1 BRU/BRS blend/ROP entity. It exposes multi-input V4L2 subdevice pads for composition, manages background color control, validates/propagates formats and compose rectangles, and writes BRx blending registers into display lists.

## Important APIs/data structures
- `struct vsp1_brx` stores the common entity, register base, V4L2 controls, per-input RPF association, and background color.
- `brx_codes[]` supports ARGB8888 and AYUV media-bus formats.
- `brx_set_format()`, `brx_get_selection()`, and `brx_set_selection()` implement BRx-specific pad behavior with compose rectangles on sink pads.
- `brx_configure_stream()` writes BRU/BRS normalization, virtual background, ROP, source selection, and blend formula registers.
- `vsp1_brx_create()` creates either a BRU or BRS entity with the correct pad count and control handler.

## Control flow
Users or internal DRM code configure sink formats and compose rectangles. Sink pad 0 selects the common format code; all other pads and the source pad are constrained to match because BRx cannot perform format conversion. During stream configuration, the display-list body receives global BRx setup and per-input blend controls based on which RPFs are connected and whether their source format is premultiplied alpha.

## Dependencies
It depends on VSP1 device, display-list, entity, pipeline, R/WPF, and video headers. It uses V4L2 subdev, controls, media-bus formats, and VSP1 BRU/BRS register definitions from `vsp1_regs.h`.

## Integration points
`vsp1_drv.c` creates BRU/BRS instances based on feature flags. `vsp1_drm.c` assigns RPFs to BRx inputs, sets compose rectangles, and uses BRx for display composition. UAPI pipelines can link BRx through the media graph.

## Risks
The BRU and BRS share much code but have different input counts and ROP capabilities. Input 1 on BRU has special routing through the ROP unit. Compose size must match the sink format because scaling is unsupported. Premultiplied-alpha handling depends on RPF format flags being accurate.

## Test/build signals
Build signals include successful compilation with BRU/BRS register macros and V4L2 controls. Runtime signals include valid BG_COLOR control, accepted ARGB/AYUV formats, `-EINVAL` for unsupported selections, correct media graph composition, and expected alpha blending in DU or mem-to-mem pipelines.
