# Research: sources/linux/drivers/gpu/drm/imx/dcss/dcss-kms.c

## Purpose
`dcss-kms.c` creates and tears down the DRM/KMS device for the i.MX8MQ DCSS display subsystem. It wires the DCSS CRTC to a device-tree bridge, initializes DRM mode configuration, registers the DRM device, and starts the client/fbdev setup.

## Important APIs/Data Structures
The file defines `dcss_kms_driver`, `dcss_drm_mode_config_funcs`, and `dcss_mode_config_helpers`. Public APIs are `dcss_kms_attach()`, `dcss_kms_detach()`, and `dcss_kms_shutdown()`. It operates on `struct dcss_kms_dev`, which embeds the `drm_device`, `dcss_crtc`, simple `drm_encoder`, and bridge connector pointer.

## Control Flow
`dcss_kms_attach()` allocates a managed DRM device, stores `dcss` in `drm->dev_private`, initializes mode limits and helper hooks, creates one vblank counter, attaches a bridge and bridge connector, initializes the DCSS CRTC, resets KMS state, starts poll helpers, registers the DRM device, and invokes `drm_client_setup()`. If any step fails, it unwinds mode config and CRTC setup. `dcss_kms_detach()` unregisters the DRM device, stops polling, shuts down atomic state, disables CRTC vblank, cleans up mode config, deinitializes the CRTC, and clears `dev_private`. `dcss_kms_shutdown()` only performs atomic shutdown.

## Dependencies
The file relies on DRM atomic helpers, DMA GEM and fbdev helpers, `drm_bridge_connector`, `drm_of_find_panel_or_bridge()`, and local `dcss_crtc_init()`/`dcss_crtc_deinit()` from the DCSS CRTC implementation. It uses `dcss-dev.h` for the parent DCSS device and `dcss-kms.h` for local types.

## Integration Points
The key integration is device-tree bridge discovery from the DCSS device node. The encoder's `possible_crtcs` mask is set to the single embedded CRTC, and `drm_bridge_attach()` links the external bridge before creating the bridge connector. `drm->dev_private` is the path used by DCSS plane and CRTC code to retrieve `struct dcss_dev`.

## Risks
`drm_of_find_panel_or_bridge()` returns a panel or bridge, but this code requires a bridge and treats a panel-only result as `-ENODEV`; the platform is expected to expose a bridge. On bridge attach failure after encoder init, cleanup is delegated to later mode-config cleanup rather than a local encoder cleanup path. The code assumes exactly one CRTC and one vblank source.

## Test/Build Signals
Build signals are successful references to DRM DMA GEM helper macros and DCSS CRTC symbols. Runtime validation should show `imx-dcss` DRM registration, a connector created through `drm_bridge_connector_init()`, one vblank initialized counter, and clean shutdown through `drm_atomic_helper_shutdown()` without lingering vblank warnings.
