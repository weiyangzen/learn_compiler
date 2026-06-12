# Research: sources/linux/drivers/gpu/drm/i915/display/intel_color.h

## Purpose
`intel_color.h` declares the public i915 display color-management interface used by CRTC, atomic commit, plane, and hardware readout code. It hides generation-specific implementation details behind stable helper functions implemented in `intel_color.c`.

## Important APIs/Data Structures
- Initialization APIs: `intel_color_init_hooks()`, `intel_color_init()`, and `intel_color_crtc_init()`.
- Atomic validation/commit APIs: `intel_color_check()`, `intel_color_prepare_commit()`, `intel_color_cleanup_commit()`, `intel_color_wait_commit()`, `intel_color_commit_noarm()`, `intel_color_commit_arm()`, and `intel_color_post_update()`.
- Programming/readback APIs: `intel_color_load_luts()`, `intel_color_modeset()`, `intel_color_get_config()`, `intel_color_lut_equal()`, and `intel_color_assert_luts()`.
- Plane color APIs: `intel_color_plane_program_pipeline()`, `intel_color_plane_commit_arm()`, and `intel_color_crtc_has_3dlut()`.
- Forward declarations keep the header light: `intel_atomic_state`, `intel_crtc_state`, `intel_crtc`, `intel_display`, `intel_dsb`, `intel_plane_state`, `drm_property_blob`, and `enum pipe`.

## Control Flow
- Callers initialize hooks on the display object, initialize per-display color resources, then initialize each CRTC's DRM color capabilities.
- During atomic commits, callers validate color state, optionally prepare a DSB color program, commit no-arm/arm registers, wait or clean up DSB resources, and run post-update hooks.
- Hardware readout callers use `intel_color_get_config()` and `intel_color_lut_equal()` to compare state.
- Plane update callers program plane color pipeline blocks before arming any associated 3D LUT change.

## Dependencies
- Includes only `<linux/types.h>` and forward declarations, relying on implementation files for DRM/i915 concrete definitions.
- API consumers must include the relevant display and atomic headers when accessing the pointed-to structures.

## Integration Points
- Used by `intel_crtc.c` for CRTC initialization, vblank color work, and update bracketing.
- Used by plane code for HDR plane color pipeline programming and 3D LUT arming.
- Used by modeset/atomic code to validate and commit CRTC color state.

## Risks
- Function ordering matters to users: cleanup without wait, arm without no-arm where required, or calling `load_luts()` when DSB owns the update can cause bad hardware programming.
- The header exposes DSB capability predicates, so users must distinguish chained DSB and gosub DSB semantics correctly.
- Forward declarations avoid compile coupling but do not protect callers from using incomplete types incorrectly in their own headers.

## Test/Build Signals
- Build failures will appear quickly if implementation signatures diverge from this header.
- Runtime validation should cover atomic commits that call the full prepare, no-arm, arm, wait, post-update, and cleanup sequence.
