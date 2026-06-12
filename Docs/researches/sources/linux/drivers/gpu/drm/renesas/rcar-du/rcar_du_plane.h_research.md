# Research: sources/linux/drivers/gpu/drm/renesas/rcar-du/rcar_du_plane.h

## Purpose
`rcar_du_plane.h` defines R-Car DU plane objects, plane state, source enumeration, constants for KMS/hardware plane counts, and plane helper APIs used by group, CRTC, and KMS code.

## Important APIs/Data Structures
- `RCAR_DU_NUM_KMS_PLANES` is 9 and `RCAR_DU_NUM_HW_PLANES` is 8.
- `enum rcar_du_plane_source` identifies memory scanout, VSPD0 live source, and VSPD1 live source.
- `struct rcar_du_plane` embeds `struct drm_plane` and links to its owning group.
- `struct rcar_du_plane_state` embeds `struct drm_plane_state` and stores format info, hardware index, source, and color-key value.
- Public functions include atomic plane checking, plane initialization, and low-level plane setup.

## Control Flow
- Inline conversion helpers map DRM state and plane objects to driver-private types.
- `rcar_du_plane_setup()` obtains the current private state and delegates to `__rcar_du_plane_setup()`.

## Dependencies
- Includes `drm/drm_plane.h`.
- Forward-declares `struct rcar_du_format_info` and `struct rcar_du_group`.

## Integration Points
- Groups own arrays of `struct rcar_du_plane`.
- KMS initialization creates planes through `rcar_du_planes_init()`.
- CRTC atomic flush and plane atomic update rely on `hwindex`, `format`, and `source` state fields.

## Risks
- `hwindex == -1` means unused; setup code must only run for visible/allocated states.
- KMS plane count differs from hardware plane count because primaries and overlays share the same physical plane pool.
- Source enum values are interpreted by generation-specific plane setup and routing logic.

## Test/Build Signals
- Compile validation comes from plane, group, and CRTC modules.
- Runtime validation includes primary/overlay plane state reset, hardware allocation, and register setup across memory and VSP sources.
