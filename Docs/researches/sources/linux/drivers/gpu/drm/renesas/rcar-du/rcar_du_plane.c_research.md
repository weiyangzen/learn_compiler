# Research: sources/linux/drivers/gpu/drm/renesas/rcar-du/rcar_du_plane.c

## Purpose
`rcar_du_plane.c` implements DU KMS plane creation, atomic validation, hardware-plane allocation, plane register setup, scanout address programming, color-key handling, alpha/zpos properties, and source-change restart signaling.

## Important APIs/Data Structures
- Public APIs include `rcar_du_atomic_check_planes()`, `__rcar_du_plane_atomic_check()`, `rcar_du_planes_init()`, and `__rcar_du_plane_setup()`.
- `struct rcar_du_plane_state` stores format info, hardware plane index, source (`MEMORY`, `VSPD0`, `VSPD1`), and color key.
- Hardware allocator helpers include `rcar_du_plane_needs_realloc()`, `rcar_du_plane_hwmask()`, and `rcar_du_plane_hwalloc()`.
- DRM plane function/helper tables provide reset, duplicate/destroy state, atomic check/update, property get/set, and scanout-buffer helper for primaries.

## Control Flow
- Atomic check first marks disabled planes and planes needing reallocation, locks all planes in affected groups, computes free hardware plane masks, then assigns fixed or free hardware plane indices.
- Per-plane atomic check validates CRTC state, scaling constraints, visibility, and supported format.
- Plane setup writes format, destination geometry, scanout pitch/source address, color key, alpha, Gen2/Gen3 format registers, and VSP source bits.
- Atomic update programs visible planes and marks the group for restart if the source changes between memory and live VSP source.
- Plane initialization creates one primary plane per CRTC plus seven overlays per group and attaches alpha, zpos, and color-key properties.

## Dependencies
- Includes DRM atomic, blend, framebuffer, fourcc, GEM DMA, and local driver/group/KMS/plane/register headers.
- Depends on `rcar_du_format_info()` for format metadata and on `struct rcar_du_group` for hardware plane ownership.

## Integration Points
- Called by `rcar_du_kms.c` during group setup for non-VSP configurations and during atomic check.
- Called by `rcar_du_crtc.c` to update plane priority and group associations.
- Calls `rcar_du_set_dpad0_vsp1_routing()` when VSPD1 source routing changes.

## Risks
- Hardware plane allocation is serialized by locking all plane states in affected groups; mistakes can produce races between check and commit.
- Two-plane formats wrap the second hardware plane with modulo 8, making fragmentation and fixed VSP plane allocation subtle.
- Source changes may require group restart and visible flicker.
- The local source contains a duplicated `return ret;` line in atomic check; it is a build/review signal in this tree.

## Test/Build Signals
- Build with non-VSP DU support validates plane objects; VSP configurations bypass this plane path for memory access.
- Runtime validation includes overlay allocation pressure, two-plane NV formats, color-key property, zpos ordering, source changes, interlaced scanout, and Gen2/Gen3 register programming.
