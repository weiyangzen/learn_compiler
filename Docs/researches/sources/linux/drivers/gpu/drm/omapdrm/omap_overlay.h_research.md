# Research: sources/linux/drivers/gpu/drm/omapdrm/omap_overlay.h

## Purpose
Defines the hardware overlay abstraction and declares overlay assignment, release, update, initialization, and destruction APIs for OMAP DRM atomic plane code.

## Important APIs/data structures
- `struct omap_hw_overlay` records a hardware overlay index, name, `enum omap_plane_id`, and `enum omap_overlay_caps`.
- `omap_overlay_assign()` can return one or two overlays for a DRM plane.
- `omap_overlay_release()` and `omap_overlay_update_state()` manage atomic map ownership and hardware disable behavior.

## Control flow
The header itself has no control flow. Its API supports this lifecycle: initialize overlays at driver setup, assign/release overlays during plane atomic checks, update hardware state during atomic commit, and destroy descriptors at teardown.

## Dependencies
Includes Linux types and depends on OMAP display enums and private state declarations from surrounding OMAP DRM headers. It references DRM atomic, plane, device, and mode-object types.

## Integration points
Consumed by `omap_plane.c` for overlay selection and by driver setup code for global overlay initialization. It is part of the OMAP DRM private hardware-resource layer rather than generic DRM panel/plane APIs.

## Risks
The header exposes `struct omap_hw_overlay` fields directly, so users can read or mutate hardware IDs/caps without accessor validation. Correct behavior depends on callers using the atomic global state protocol.

## Test/build signals
Compilation catches mismatches in overlay APIs and required OMAP enum visibility. Runtime validation is through atomic plane tests that exercise overlay assignment and release.
