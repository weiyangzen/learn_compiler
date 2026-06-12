# Research: sources/linux/drivers/gpu/drm/i915/display/intel_sprite.h

## Purpose
Declares the public interface for legacy sprite/overlay plane support used by the i915 display code. It exposes plane construction, source-coordinate and rotation validation, and generation-specific cdclk helpers while compiling to a stubbed constructor outside `I915`.

## Important APIs/Data Structures
- `intel_sprite_plane_create(struct intel_display *display, enum pipe pipe, int plane)` creates one overlay plane for a pipe.
- `intel_plane_check_src_coordinates()` validates source rectangle coordinates for supported sprite hardware.
- `chv_plane_check_rotation()` enforces Cherryview rotation/reflection restrictions.
- `ivb_plane_min_cdclk()`, `hsw_plane_min_cdclk()`, and `vlv_plane_min_cdclk()` report required display clock for plane fetch.
- Forward declarations keep the header independent of full display and plane-state definitions.

## Control Flow
There is no runtime flow in the header. With `I915` enabled it exposes real functions implemented in `intel_sprite.c`; without `I915`, `intel_sprite_plane_create()` is an inline stub returning `NULL`, preventing non-i915 builds from instantiating these legacy sprite planes.

## Dependencies
- Includes only `<linux/types.h>` for basic types.
- Depends on external definitions of `struct intel_display`, `struct intel_plane_state`, `struct intel_crtc_state`, `struct intel_plane`, and `enum pipe` supplied by users of the header.

## Integration Points
- Included by display initialization code that decides whether to create legacy sprite planes.
- Included by modules that need shared source-coordinate, rotation, or cdclk helpers for older plane families.
- The `I915` guard is part of the i915/Xe display split: i915 builds get full legacy support, while non-i915 builds avoid linking those objects.

## Risks
- Prototype drift between this header and `intel_sprite.c` breaks callers across the display tree.
- The non-i915 stub hides functionality; accidental use in a build that expects real planes would silently return `NULL`.
- Adding new helper declarations here exposes them beyond this implementation boundary and can make future refactors harder.

## Test/Build Signals
- Build coverage should include both `I915` and non-`I915` configurations to catch stub/signature mismatches.
- Link errors indicate declarations without matching compiled implementations.
- Plane enumeration tests on legacy i915 platforms indirectly validate that callers use `intel_sprite_plane_create()` only where supported.
