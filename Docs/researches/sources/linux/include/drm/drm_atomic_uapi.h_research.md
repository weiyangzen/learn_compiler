# Research: sources/linux/include/drm/drm_atomic_uapi.h

## Purpose
This header declares UAPI-facing atomic state setters that translate userspace property changes into internal CRTC, plane, connector, framebuffer, and color pipeline state mutations. It is the narrow mutation API used by the atomic property layer instead of direct field writes.

## Important APIs/data structures
- `drm_atomic_set_mode_for_crtc()` installs a display mode into a CRTC state.
- `drm_atomic_set_mode_prop_for_crtc()` installs a mode property blob into a CRTC state.
- `drm_atomic_set_crtc_for_plane()` and `drm_atomic_set_crtc_for_connector()` bind plane or connector state to a CRTC.
- `drm_atomic_set_fb_for_plane()` updates the framebuffer reference in plane state.
- `drm_atomic_set_colorop_for_plane()` attaches a color operation pipeline entry to plane state.

## Control flow
Atomic IOCTL property parsing builds or finds the relevant object state, then calls these setters as standardized properties are decoded. Setters update references and related derived fields so the later atomic check phase sees a coherent state. The final commit path then consumes those state objects through the normal DRM atomic machinery.

## Dependencies
The header forward declares DRM state and object types plus `dma_fence`, framebuffers, property blobs, display modes, and colorops. It relies on `drm_atomic.h`, plane/connector/CRTC state definitions, and property blob lifetime handling in implementation files.

## Integration points
The functions are called by DRM atomic UAPI/property code and by driver helper paths that need to assemble atomic state programmatically. They connect userspace-visible object properties to internal `drm_atomic_state` transactions.

## Risks
Directly writing fields such as `plane_state->fb`, `plane_state->crtc`, or `conn_state->crtc` can skip reference and consistency handling; this header explicitly provides the safer entry points. Mode blobs and framebuffers require correct lifetime management. Invalid object pairings must be rejected during setter or atomic check processing.

## Test/build signals
Build coverage comes from atomic property code and drivers using these declarations. Runtime signals include atomic IOCTL tests for mode setting, plane enable/disable, framebuffer replacement, connector routing, and color pipeline property updates.
