# Research: sources/linux/drivers/gpu/drm/udl/udl_drv.h

## Purpose
Provides shared UDL driver declarations, metadata, device structures, URB pool structures, and cross-file prototypes.

## Important APIs and Data Structures
Defines driver name/version constants, `struct urb_node`, `struct urb_list`, and `struct udl_device`. The device embeds `struct drm_device`, a USB interface pointer, SKU pixel limit, EDID state, and URB-list synchronization. Prototypes cover modeset init, connector init, URB get/submit/sync/completion, init/drop, standard channel selection, and horizontal-line rendering.

## Control Flow
The header has no runtime flow but defines the state shared by USB probe, modeset updates, EDID reads, and transfer compression.

## Dependencies
Includes Linux MM and USB types plus DRM connector, CRTC, device, encoder, framebuffer, GEM, and plane types.

## Integration Points
Included by all UDL C files in this subset. `to_udl()` and `udl_to_usb_device()` are the main conversion helpers linking DRM and USB contexts.

## Risks
Structure layout changes affect all UDL files. URB list fields are concurrency-sensitive and must match locking/waitqueue use in `udl_main.c`.

## Test and Build Signals
Build success across all UDL objects validates prototypes. Runtime signals include correct device lookup from DRM callbacks and USB URB lifecycle paths.
