# Research: sources/linux/drivers/gpu/drm/logicvc/logicvc_layer.h

## Purpose
Declares LogiCVC layer constants, configuration structures, format descriptors, plane wrapper, and layer management APIs.

## Important APIs/Data Structures
Defines colorspace and alpha-mode constants, `struct logicvc_layer_buffer_setup`, `struct logicvc_layer_config`, `struct logicvc_layer_formats`, and `struct logicvc_layer` with OF node, DRM plane, list node, index, formats, and parsed config.

## Control Flow
No runtime control flow beyond function declarations. It defines the shape of data consumed by plane atomic update and layer initialization.

## Dependencies
Depends on Linux OF/types and DRM plane declarations. It references `struct logicvc_drm` through prototypes without including the DRM state header directly.

## Integration Points
Included by CRTC, DRM probe, mode config, and layer implementation to find primary planes and attach overlays to the CRTC.

## Risks
Configuration fields are trusted after parse; invalid colorspace/depth/alpha combinations result in missing formats. Buffer setup members are small integer fields, so clamping in implementation matters.

## Test/Build Signals
Compile-time signal is stable layer ABI across LogicVC units. Runtime signal is correct creation and lookup of primary and overlay layers.
