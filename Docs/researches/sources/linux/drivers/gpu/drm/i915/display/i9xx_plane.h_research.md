# Research: sources/linux/drivers/gpu/drm/i915/display/i9xx_plane.h

## Purpose
This header declares the i9xx primary-plane interface used by other i915 display code. It exposes plane creation, surface validation, stride/alignment helpers, and initial plane state readout/fixup, with stubs for non-i915 builds.

## Important APIs and Data Structures
- `i965_plane_max_stride()` reports the maximum stride for gen4+ style primary planes.
- `vlv_plane_min_alignment()` reports VLV/CHV surface alignment requirements.
- `i9xx_check_plane_surface()` validates and computes surface placement for a plane state.
- `i965_plane_surf_offset()` returns the computed aligned surface offset.
- `intel_primary_plane_create()` creates a primary plane for a pipe.
- `i9xx_get_initial_plane_config()` and `i9xx_fixup_initial_plane_config()` support firmware framebuffer takeover.
- Forward declarations keep the header light for plane, CRTC, framebuffer, format, and display types.

## Control Flow
- With `I915` defined, the header exposes real declarations implemented in `i9xx_plane.c`.
- Without `I915`, inline stubs return zero, `NULL`, or false and perform no action.

## Dependencies
- Includes `<linux/types.h>` for fixed-width and boolean types.
- Depends on DRM format/framebuffer structures and i915 display structures through forward declarations.
- The real implementation depends on `i9xx_plane_regs.h` and numerous display helpers, but this header does not include them.

## Integration Points
- Display pipe setup includes this header to instantiate primary planes.
- Atomic validation code can call `i9xx_check_plane_surface()` through shared paths.
- Initial framebuffer takeover paths use the readout and fixup declarations.
- Other plane code may reuse the exported stride and alignment helpers.

## Risks
- The non-I915 stub for `i965_plane_max_stride()` has a different parameter list than the I915 declaration, which is acceptable only if the stub path matches its callers.
- The `vlv_plane_min_alignment()` declaration names the third argument `colot_plane`, a spelling issue that does not affect ABI but can confuse readers.
- Consumers must handle `NULL` primary-plane creation when using stubs.
- Header/source prototype drift would break real i915 builds.

## Test and Build Signals
- Compile with `I915` validates prototypes against `i9xx_plane.c`.
- Compile without `I915` validates fallback stubs.
- Runtime validation is provided by callers of the implementation, not by the header.
