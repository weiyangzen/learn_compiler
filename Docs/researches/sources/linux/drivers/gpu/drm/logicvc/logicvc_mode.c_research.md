# Research: sources/linux/drivers/gpu/drm/logicvc/logicvc_mode.c

## Purpose
Initializes and finalizes the LogiCVC DRM mode configuration, vblank subsystem, framebuffer creation hooks, atomic commit hooks, display bounds, preferred depth, and polling.

## Important APIs/Data Structures
Important APIs are `logicvc_mode_init()` and `logicvc_mode_fini()`. Static `logicvc_mode_config_funcs` wires `drm_gem_fb_create`, `drm_atomic_helper_check`, and `drm_atomic_helper_commit`.

## Control Flow
Initialization calls `drm_vblank_init()`, retrieves the primary layer, derives preferred depth from the primary layer format plus alpha when applicable, sets min/max dimensions, assigns mode config funcs, resets mode config, and starts KMS helper polling. Finalization stops helper polling.

## Dependencies
Depends on DRM atomic, GEM framebuffer, mode config, panel/probe/vblank helpers, and local LogicVC layer/interface state.

## Integration Points
Called near the end of probe after CRTC, planes, and interface have been registered, and undone during remove or probe failure after mode setup.

## Risks
The code assumes one CRTC count already exists in mode_config when vblank is initialized. Preferred depth depends on layer format lookup; missing primary layer aborts KMS setup.

## Test/Build Signals
Build signal is successful linkage with DRM helpers. Runtime signals include working fb creation, atomic commits, vblank init success, and connector polling.
