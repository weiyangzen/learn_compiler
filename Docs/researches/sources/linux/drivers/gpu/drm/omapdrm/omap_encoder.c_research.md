# Research: sources/linux/drivers/gpu/drm/omapdrm/omap_encoder.c

## Purpose
This file implements the OMAP DRM encoder wrapper for a DSS output. Its main job is to propagate adjusted DRM display modes into DSS `videomode` timings while restoring bus flags that are lost in mode-to-videomode conversions.

## Important APIs/Data Structures
`struct omap_encoder` embeds `struct drm_encoder` and stores the associated `omap_dss_device` output. Public API `omap_encoder_init()` allocates and initializes the encoder. Internal helpers include `omap_encoder_update_videomode_flags()` and `omap_encoder_mode_set()`.

## Control Flow
Encoder init allocates an OMAP encoder, stores the output, initializes a DRM TMDS encoder, and attaches helper funcs. On mode set, the encoder finds its connector, converts the adjusted mode to `videomode`, walks bridge timings in the output bridge chain to restore DE/pixel/sync bus flags, applies connector display bus flags, and calls `dss_mgr_set_timings()` on the output.

## Dependencies
It depends on DRM bridge, CRTC, mode helper, and EDID/display-info types, plus `omap_drv.h` and DSS manager timing helpers.

## Integration Points
`omap_drv.c` creates one encoder per connected DSS output and attaches the output bridge chain to it. `output.c` forwards `dss_mgr_set_timings()` into CRTC/DISPC timing state. Downstream bridges and connectors supply bus flags used by this encoder.

## Risks
The code comments identify a hack: DRM display modes do not preserve all videomode flags, so bus flags are reconstructed from bridge timings and connector display info. It assumes the matching connector is found in the connector list; if not, display info access would be unsafe. The encoder type is always `DRM_MODE_ENCODER_TMDS`, even for non-HDMI outputs in this abstraction.

## Test/Build Signals
Build signals include successful DRM encoder/helper compilation. Runtime signals include correct HSYNC/VSYNC/DE/pixel edge behavior, especially with panels/bridges providing bus flags, and successful mode-setting through DSS manager timing propagation.
