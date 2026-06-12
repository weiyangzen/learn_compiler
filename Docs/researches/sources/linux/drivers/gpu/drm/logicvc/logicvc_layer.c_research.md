# Research: sources/linux/drivers/gpu/drm/logicvc/logicvc_layer.c

## Purpose
Implements LogiCVC layers as DRM planes, including device-tree layer parsing, format selection, plane atomic checks, hardware register updates, reserved-memory offset translation, alpha setup, z-position, and layer list management.

## Important APIs/Data Structures
Important APIs are `logicvc_layers_init()`, `logicvc_layers_attach_crtc()`, `logicvc_layer_get_primary()`, `logicvc_layer_get_from_index()`, `logicvc_layer_get_from_type()`, and `logicvc_layer_buffer_find_setup()`. Important local data includes format tables for RGB565, XRGB/XBGR8888, and ARGB/ABGR8888.

## Control Flow
Layer initialization walks the `layers` OF child, validates unique `reg` indexes, parses each layer config, selects formats, optionally converts the final layer into a background color layer, registers a universal plane, adds helper callbacks, sets alpha/zpos properties, and links it into `layers_list`. Atomic update writes dimensions, address or offset-derived buffer registers, position, alpha, and control bits, with vertical position written last to synchronize changes.

## Dependencies
Depends on DRM atomic/plane/blend/framebuffer helpers, GEM DMA address extraction, OF parsing helpers, LogiCVC config/caps, and register definitions.

## Integration Points
Layers are initialized before CRTC so the primary plane can be passed to `drm_crtc_init_with_planes()`. Plane updates are driven by DRM atomic commits and write directly to hardware registers.

## Risks
For IP without direct layer-address registers, framebuffer memory must live within reserved memory and be expressible through buffer selection plus vertical/horizontal offsets. Only a narrow RGB format set is supported. Positioning is allowed only for configurable overlay layers that are not the final layer.

## Test/Build Signals
Build signal is successful plane registration. Runtime signals include primary plane discovery, valid atomic plane checks, correct framebuffer placement, and visible layer updates without offset calculation errors.
