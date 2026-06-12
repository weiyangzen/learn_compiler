# Research: sources/linux/drivers/gpu/drm/gma500/framebuffer.c

## Purpose
This file initializes GMA500 modesetting and restricts user framebuffer creation to formats and pitch alignments the hardware can scan out.

## Important APIs/Data Structures
Public functions are `psb_modeset_init` and `psb_modeset_cleanup`. The local `psb_user_framebuffer_create` enforces framebuffer constraints before delegating to `drm_gem_fb_create`. `psb_mode_funcs` installs that framebuffer factory. `psb_setup_outputs` creates connector properties, calls chip output init, and assigns encoder CRTC/clone masks.

## Control Flow
Modeset init calls `drmm_mode_config_init`, sets min dimensions and mode functions, creates one CRTC per `dev_priv->num_pipe`, sets max dimensions, initializes outputs, runs optional chip errata, and marks modeset active. Output setup creates scaling and backlight properties, calls `ops->output_init`, iterates connectors, determines CRTC masks from each `gma_encoder->type`, and computes clone masks. Cleanup stops KMS polling when modeset was initialized.

## Dependencies
It depends on DRM mode config, DRM GEM framebuffer helpers, local framebuffer declarations, PSB private state, chip ops, and connector/encoder helpers defined elsewhere in GMA500.

## Integration Points
`cdv_device.c` supplies `output_init`, masks, and errata callbacks for Cedarview. `cdv_intel_*` connector constructors create the connectors that this file finalizes with possible CRTCs. `gma_display.c` provides shared CRTC behavior through CRTC init outside this file.

## Risks
Framebuffer creation rejects unknown depths, YUV-like formats with no depth, formats above 4 bytes per pixel, and pitches not aligned to 64 bytes. Missing `break` after `INTEL_OUTPUT_EDP` is harmless at the end of the switch but fragile if new cases are appended. Output setup tolerates backlight property creation failure, so LVDS property attachment can be absent.

## Test/Build Signals
Build signals require mode config and GEM framebuffer helpers. Runtime signals include user framebuffer creation failing for unaligned pitch, connectors receiving expected possible CRTC masks, CRTC count matching chip ops, and successful modeset cleanup without poll warnings.
