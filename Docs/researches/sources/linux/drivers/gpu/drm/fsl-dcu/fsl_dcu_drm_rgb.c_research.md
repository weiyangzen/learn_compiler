# Research: sources/linux/drivers/gpu/drm/fsl-dcu/fsl_dcu_drm_rgb.c

## Purpose
This file creates the simple RGB/LVDS encoder and attaches either a legacy panel, a graph panel, or a bridge to the fsl-dcu DRM device.

## Important APIs/Data Structures
Public entry points are `fsl_dcu_drm_encoder_create()` and `fsl_dcu_create_outputs()`. Connector callbacks are provided by `fsl_dcu_drm_connector_funcs`, and helper callbacks by `connector_helper_funcs`. `fsl_dcu_attach_panel()` initializes and registers the embedded connector for direct panel use.

## Control Flow
Encoder creation sets `possible_crtcs`, enables TCON bypass when available, and initializes a simple LVDS encoder. Output creation first checks the legacy `fsl,panel` phandle, then falls back to `drm_of_find_panel_or_bridge()`. Panel outputs are attached through a DRM connector that gets modes from `drm_panel_get_modes()` and enforces horizontal display alignment to 16 pixels. Bridge outputs attach directly to the encoder.

## Dependencies
The file depends on OF graph helpers, DRM bridge/panel/of/simple encoder APIs, DRM atomic connector helpers, and the local TCON helper.

## Integration Points
Called by `fsl_dcu_drm_modeset_init()` after CRTC and encoder creation. The optional TCON is initialized in the platform driver and toggled here. Panel mode validation complements the DCU width register encoding, where horizontal resolution is represented in sixteenths.

## Risks
`fsl_dcu_attach_panel()` records the encoder but does not store the panel argument into the connector; callers set it before calling. The connector is registered manually, so errors must preserve cleanup order. Horizontal alignment rejects modes whose `hdisplay` is not a multiple of 16, which can surprise panels with otherwise valid timings.

## Test/Build Signals
Runtime signals include successful binding with legacy `fsl,panel`, graph panel, and bridge device-tree descriptions; mode enumeration through panel EDID/fixed modes; and rejection of unaligned modes. Build coverage requires DRM panel and bridge helpers.
