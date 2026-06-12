# Research: sources/linux/drivers/gpu/drm/omapdrm/omap_plane.h

## Purpose
Declares the OMAP DRM plane construction and common plane/CRTC property APIs.

## Important APIs/data structures
- `omap_plane_init()` creates a DRM universal plane for a hardware overlay index.
- `omap_plane_install_properties()` attaches shared OMAP properties, including rotation when DMM exists and z-order.
- `is_omap_plane_dual_overlay()` reports whether a plane state uses a secondary hardware overlay.

## Control flow
No direct control flow is present. The declared APIs support driver initialization, property installation for planes/CRTC objects, and runtime checks by code that needs to know whether a plane consumes two overlays.

## Dependencies
Includes Linux types and references DRM device, plane, mode-object, and plane-type definitions.

## Integration points
Used by OMAP DRM setup and other OMAP display code that needs to initialize planes or inspect dual-overlay state.

## Risks
`is_omap_plane_dual_overlay()` expects an OMAP-specific plane state; passing a non-OMAP plane state would be invalid. Property installation must be called consistently so userspace sees the same OMAP properties on relevant objects.

## Test/build signals
Compilation validates signature consistency with `omap_plane.c`. Runtime coverage comes from plane creation and atomic modesetting paths.
