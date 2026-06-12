# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dpt.c

## Purpose
`intel_dpt.c` configures Display Page Table usage and preserves DPT-backed framebuffer mappings across suspend/resume. DPT is used when a framebuffer is mapped to display hardware through a GGTT-to-DPT page table rather than a direct GGTT mapping.

## Important APIs/data structures
The file exports `intel_dpt_configure()`, `intel_dpt_suspend()`, and `intel_dpt_resume()`. It operates on `struct intel_crtc`, `struct intel_display`, `struct drm_framebuffer`, and `struct intel_framebuffer`, specifically checking `intel_framebuffer::dpt`.

## Control flow
`intel_dpt_configure()` toggles DPT-disable chicken bits depending on `display->params.enable_dpt`. On display version 14 it iterates all non-cursor planes on the CRTC and updates `PLANE_CHICKEN(pipe, plane_id)`. On display version 13 it updates the global `CHICKEN_MISC_2` bit. Suspend and resume paths first reject devices without display support, lock `mode_config.fb_lock`, iterate all DRM framebuffers, and call parent DPT suspend/resume hooks for each framebuffer with a non-null DPT.

## Dependencies
The file depends on display register access through `intel_de.h`, register definitions from `intel_display_regs.h` and `skl_universal_plane_regs.h`, display object definitions, `intel_dpt.h`, and parent callbacks in `intel_parent.h`.

## Integration points
`intel_fb.c` decides whether a modifier uses DPT, while `intel_fb_pin.c` pins DPT-backed framebuffers. This file handles the display-register enablement and lifecycle restore calls that must surround lower-level GGTT suspend/resume.

## Risks
Suspend/resume ordering is explicit: DPT suspend must occur before GGTT suspend, and DPT resume after GGTT resume. Missing a framebuffer under `fb_lock`, toggling the wrong chicken register for a display version, or including cursor planes in the version 14 loop would risk invalid scanout mappings.

## Test/build signals
Compile coverage validates register names and parent hook signatures. Runtime signals include successful suspend/resume with DPT-enabled tiled framebuffers, absence of display faults after hibernation or S3RST-to-S4, and expected behavior when `enable_dpt` is toggled.
