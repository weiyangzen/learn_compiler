# Research: sources/linux/drivers/gpu/drm/arm/display/komeda/komeda_plane.c

## Purpose
This file implements Komeda DRM plane creation and plane atomic validation. A plane represents a usable layer capability group, while actual hardware programming is deferred to CRTC/pipeline commits.

## Important APIs/data structures
The exported API is `komeda_kms_add_planes()`. Internal functions create `drm_plane` objects, initialize `komeda_plane_state`, validate formats/modifiers, calculate possible CRTCs, mark slave-plane masks, and build `komeda_data_flow_cfg` from DRM plane state.

## Control flow
Plane atomic check rejects updates on disabled CRTCs, skips inactive CRTCs, initializes data flow from source/destination rectangles, normalized zpos, blend mode, alpha, rotation, and framebuffer caps, then asks generic pipeline code to build normal or split layer data flow. Plane atomic update is empty because CRTC flush updates hardware components. Plane creation gets fourcc lists per layer type, initializes universal planes with modifiers, and adds rotation, alpha, blend, color, and zpos properties.

## Dependencies
It depends on DRM atomic/helper/blend/print APIs, Komeda device/KMS/framebuffer/format helpers, and generic pipeline state builders.

## Integration points
`komeda_kms_attach()` calls `komeda_kms_add_planes()`. Plane checks feed `komeda_pipeline_state.c` to reserve layers/scalers/compositor inputs. D71 update callbacks later consume the component states built here.

## Risks
Layer split consumes two z-order positions and requires a right layer of matching type. Rotation simplification must align with format-supported rotations. Possible CRTC masks must reflect master/slave sharing or planes can be exposed to invalid CRTCs.

## Test/build signals
Signals include expected DRM plane enumeration, property presence, atomic rejection of invalid rotations/formats/disabled CRTCs, and correct rendering for primary/overlay and split-layer planes.
