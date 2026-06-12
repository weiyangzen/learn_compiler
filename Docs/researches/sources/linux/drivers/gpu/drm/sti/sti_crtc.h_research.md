# Research: sources/linux/drivers/gpu/drm/sti/sti_crtc.h

## Purpose
`sti_crtc.h` publishes the minimal CRTC interface used by other STi DRM components. It hides CRTC implementation details while allowing compositor creation, VTG vblank callbacks, and output-routing checks.

## Important APIs/Data Structures
The declared APIs are `sti_crtc_init()`, `sti_crtc_vblank_cb()`, and `sti_crtc_is_main()`. The header forward-declares DRM and STi mixer types instead of including their full definitions.

## Control Flow
There is no runtime control flow in the header. It defines call boundaries: compositor code initializes CRTCs, compositor probe installs the vblank callback into notifier blocks, and TVOUT/output code queries whether an encoder's CRTC is on the main path.

## Dependencies
The header depends only on forward declarations for `struct drm_crtc`, `struct drm_device`, `struct drm_plane`, `struct notifier_block`, and `struct sti_mixer`.

## Integration Points
`sti_compositor.c` uses `sti_crtc_init()` and assigns `sti_crtc_vblank_cb()` into notifier blocks. `sti_tvout.c` uses `sti_crtc_is_main()` to route HDMI, HDA, and DVO VIP inputs to main or auxiliary timing paths.

## Risks
The small interface means most invariants are implicit: callers must pass a mixer whose embedded DRM CRTC remains valid, and notifier data must be the matching CRTC for the pipe index used by compositor arrays.

## Test/Build Signals
Compile signals are clean linkage between compositor, TVOUT, and CRTC implementation. Runtime signals are successful CRTC creation and correct main/aux routing in TVOUT debugfs and output enable paths.
