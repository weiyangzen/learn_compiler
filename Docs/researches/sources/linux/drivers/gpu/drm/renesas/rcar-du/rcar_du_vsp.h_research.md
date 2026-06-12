# Research: sources/linux/drivers/gpu/drm/renesas/rcar-du/rcar_du_vsp.h

## Purpose
This header declares the R-Car DU to VSP integration layer and defines the DRM plane and plane-state wrappers used when the DU delegates composition to VSP1.

## Important APIs and Data Structures
`struct rcar_du_vsp_plane` embeds `struct drm_plane` with a VSP pointer and RPF index. `struct rcar_du_vsp` tracks the VSP device, device link, owning DU device, plane array, and plane count. `struct rcar_du_vsp_plane_state` embeds `struct drm_plane_state`, cached DU format metadata, and up to three framebuffer sg tables. Inline converters `to_rcar_vsp_plane()` and `to_rcar_vsp_plane_state()` expose container conversions. Function declarations are conditionally real or stubs depending on `CONFIG_DRM_RCAR_VSP`.

## Control Flow
The header does not execute code beyond inline conversions and disabled-config stubs. In enabled builds, callers invoke the C implementation. In disabled builds, initialization and mapping fail with `-ENXIO` while control functions become no-ops.

## Dependencies
It depends on DRM plane types and forward declarations for DU, framebuffer, format, and scatterlist structures. The conditional API depends on `CONFIG_DRM_RCAR_VSP`.

## Integration Points
CRTC setup calls the VSP enable, disable, and flush APIs. Plane helpers use the private plane state. Writeback reuses map and unmap APIs so captured framebuffers are visible to the VSP.

## Risks
The stub behavior means code paths must tolerate `-ENXIO` during KMS initialization when VSP support is absent. The fixed `sg_tables[3]` assumes supported formats have no more than three planes, matching DRM/V4L2 formats used by the driver.

## Test and Build Signals
Compile both with and without `CONFIG_DRM_RCAR_VSP` to validate real and stub APIs. Runtime coverage is visible when KMS successfully creates VSP-backed planes and maps multi-planar framebuffers.
