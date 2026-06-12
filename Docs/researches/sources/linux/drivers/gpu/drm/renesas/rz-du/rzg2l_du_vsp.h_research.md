# Research: sources/linux/drivers/gpu/drm/renesas/rz-du/rzg2l_du_vsp.h

## Purpose
This header defines the RZ/G2L DU VSP private wrappers and declares VSP compositor entry points.

## Important APIs and Data Structures
`struct rzg2l_du_vsp_plane` embeds a DRM plane plus VSP pointer and index. `struct rzg2l_du_vsp` stores the VSP device pointer and owning DU device. `struct rzg2l_du_vsp_plane_state` embeds DRM plane state and cached format info. Inline converters provide container access.

## Control Flow
When `CONFIG_VIDEO_RENESAS_VSP1` is enabled, the declared functions are implemented by the C file. Otherwise initialization returns `-ENXIO`, control hooks are no-ops, and plane lookup returns `ERR_PTR(-ENXIO)`.

## Dependencies
It depends on DRM plane declarations, Linux container and scatterlist headers, and local CRTC/driver forward declarations. The feature gate follows the VSP1 media driver symbol rather than a DU-specific symbol.

## Integration Points
CRTC, KMS, and VSP C files share the structures. CRTC creation asks for a DRM plane by pipe index, and CRTC atomic hooks call VSP enable/disable/flush.

## Risks
The stubbed configuration cannot create a usable DU CRTC because the main Kconfig depends on VSP1; if that dependency changes, callers must handle `-ENXIO` paths carefully. The VSP struct is minimal and assumes managed DRM cleanup covers plane lifetime.

## Test and Build Signals
Build with VSP1 enabled is the primary supported case. Compile-test without VSP1 validates the stubs if Kconfig permits it.
