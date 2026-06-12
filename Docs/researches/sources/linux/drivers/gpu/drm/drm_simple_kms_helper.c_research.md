# Research: sources/linux/drivers/gpu/drm/drm_simple_kms_helper.c

## Purpose

This file implements helper glue for simple display pipelines made from one primary plane, one CRTC, one encoder, and optionally one connector or bridge. It lets small drivers provide `drm_simple_display_pipe_funcs` instead of hand-writing full CRTC and plane vtables.

## Important APIs/Data Structures

The central data structure is `struct drm_simple_display_pipe`, which embeds `encoder`, `plane`, and `crtc` objects and points to driver callbacks. Exported APIs are `drm_simple_encoder_init()`, `__drmm_simple_encoder_alloc()`, `drm_simple_display_pipe_attach_bridge()`, and `drm_simple_display_pipe_init()`.

Static vtables include `drm_simple_kms_crtc_helper_funcs`, `drm_simple_kms_crtc_funcs`, `drm_simple_kms_plane_helper_funcs`, and `drm_simple_kms_plane_funcs`. They forward to optional simple-pipe callbacks or atomic/GEM defaults.

## Control Flow

Initialization stores the connector and callback table, attaches plane helpers, creates a universal primary plane, attaches CRTC helpers, initializes the CRTC with that plane, initializes an encoder, and attaches the connector if provided. Bridge attachment wraps `drm_bridge_attach()`.

Atomic CRTC checking validates the primary plane when enabled and adds affected planes. CRTC enable/disable call the pipe callbacks. Plane check enforces no scaling, then calls the driver check callback for visible planes. Plane prepare falls back to GEM prepare if the driver does not provide custom framebuffer preparation.

## Dependencies

This file depends on DRM atomic helpers, GEM plane helpers, bridge helpers, managed encoder allocation, connector attachment, and simple KMS helper declarations. It requires linear format modifiers by default through `drm_simple_kms_format_mod_supported()`.

## Integration Points

Small KMS drivers call `drm_simple_display_pipe_init()` from modeset setup and implement only the callbacks needed by their hardware. Drivers with bridges call `drm_simple_display_pipe_attach_bridge()` after pipe setup.

## Risks

The helper enforces no scaling and linear modifiers, which is correct for many simple devices but too restrictive for more capable hardware. If a driver provides `cleanup_fb` but not `prepare_fb`, the fallback warns because the ownership model would be inconsistent. Optional callback omissions must match hardware needs, especially vblank and framebuffer access hooks.

## Test/Build Signals

Build signals include exported simple-KMS symbols and successful compilation of drivers using the helper. Runtime tests should cover pipe init with and without connector, bridge attach, atomic enable/disable/update callbacks, no-scaling rejection, GEM framebuffer prepare fallback, vblank callback forwarding, and linear modifier enforcement.
