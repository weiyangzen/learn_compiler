# Research: sources/linux/drivers/gpu/drm/vkms/vkms_output.c

## Purpose
This file initializes a VKMS display topology from the runtime VKMS configuration. It creates planes, CRTCs, optional writeback connectors, encoders, and connectors, then wires their possible relationships into DRM mode configuration.

## Important APIs/data structures
- `vkms_output_init(struct vkms_device *vkmsdev)` is the file's entry point.
- `struct vkms_config_plane`, `vkms_config_crtc`, `vkms_config_encoder`, and `vkms_config_connector` drive object creation and relationship wiring.
- `vkms_plane_init()`, `vkms_crtc_init()`, `vkms_enable_writeback_connector()`, and `vkms_connector_init()` create the concrete DRM objects.
- DRM helpers used include `drmm_kzalloc()`, `drmm_encoder_init()`, `drm_crtc_mask()`, `drm_encoder_mask()`, `drm_connector_attach_encoder()`, and `drm_mode_config_reset()`.

## Control flow
Initialization first validates `vkmsdev->config`. It creates every configured plane, then creates each CRTC using its configured primary and optional cursor plane. If a CRTC has writeback enabled, it initializes the writeback connector. After CRTCs exist, it fills each plane's `possible_crtcs` mask, allocates and initializes each virtual encoder, sets encoder clone and CRTC masks, adds writeback clone relationships where needed, creates connectors, attaches each connector to its possible encoders, and finally resets DRM mode configuration.

## Dependencies
The file depends on VKMS config iteration helpers, VKMS connector and CRTC constructors, DRM managed allocation, DRM encoder and connector helpers, and DRM logging.

## Integration points
This is the bridge between parsed VKMS configuration and DRM object registration. It stores created DRM objects back into the config nodes so later KMS paths can traverse from config to live objects. Writeback integration also links encoder clone masks between regular encoders and CRTC writeback encoders.

## Risks
Errors after partial object creation rely on DRM managed cleanup and caller unwind. The function logs writeback initialization failure but does not immediately return that error, which may leave a CRTC without requested writeback. All relationship masks assume every referenced possible CRTC and encoder was successfully created earlier.

## Test/build signals
Build signals are successful linkage with VKMS config helpers and DRM managed APIs. Runtime signals include successful VKMS device creation with custom configs, `drm_mode_config_reset()` completion, valid connector-encoder-CRTC masks, and writeback availability when config enables it.
