# Research: sources/linux/drivers/gpu/drm/imx/dc/dc-kms.h

## Purpose
This header defines i.MX8 DC DRM CRTC and plane wrapper structures used by KMS, CRTC, and plane implementation files.

## Important APIs/Data Structures
- `DC_CRTC_IRQS` defines five IRQs per CRTC.
- `struct dc_crtc_irq` records IRQ metadata.
- `struct dc_crtc` embeds `drm_crtc` and links display engine, constant frames, external destinations, frame generator, IRQ numbers, completions, pending event, and IRQ array.
- `struct dc_plane` embeds `drm_plane` and links fetch unit, constant frame, layer blend, and content external destination.

## Control Flow
The header provides shared state layouts. `dc_crtc_init()` fills `dc_crtc`, `dc_plane_init()` fills `dc_plane`, and atomic callbacks later use the stored hardware block pointers.

## Dependencies
- Linux completion support.
- DRM CRTC, plane, and vblank headers.
- Local display-engine, fetch-unit, and pixel-engine headers.

## Integration Points
- `dc-drv.h` embeds arrays of these structures in `dc_drm_device`.
- `dc-crtc.c` and `dc-plane.c` use these wrappers for container conversions and hardware programming.

## Risks
- The design assumes one primary plane per display and five IRQs per CRTC.
- Raw hardware pointers must be populated before atomic callbacks run.

## Test/Build Signals
- Compile-time checks catch structure member drift in CRTC/plane code.
- Runtime KMS init validates pointer wiring and IRQ assignment.
