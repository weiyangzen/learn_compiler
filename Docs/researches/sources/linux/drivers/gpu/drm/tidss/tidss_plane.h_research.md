# Research: sources/linux/drivers/gpu/drm/tidss/tidss_plane.h

## Purpose
Declares the TIDSS DRM plane wrapper and plane-related public APIs.

## Important APIs/Data Structures
`struct tidss_plane` embeds `struct drm_plane` and records `hw_plane_id`. `to_tidss_plane()` converts DRM plane pointers. Public APIs are `tidss_plane_create` and `tidss_plane_error_irq`.

## Control Flow
No runtime flow exists in the header. KMS creates planes through this API, and IRQ code reports hardware errors through it.

## Dependencies
Includes DRM plane definitions and forward-declares `struct tidss_device`.

## Integration Points
Used by KMS, DISPC-facing plane implementation, and IRQ dispatch. The hardware plane ID links DRM planes to DISPC VID instances.

## Risks
The wrapper assumes every TIDSS plane is embedded exactly as declared; incorrect casts would corrupt state. Hardware IDs must match feature-table ordering.

## Test/Build Signals
Build verifies object layout use. Runtime signs are correctly attributed plane setup and underflow messages.
