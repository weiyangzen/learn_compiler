# Research: sources/linux/drivers/gpu/drm/gma500/cdv_intel_hdmi.c

## Purpose
This file implements Cedarview HDMI/TMDS connector and encoder support for SDVOB/SDVOC hardware registers used as HDMI ports.

## Important APIs/Data Structures
The public entry point is `cdv_hdmi_init()`. `struct mid_intel_hdmi_priv` stores the HDMI control register, saved register value, sink/audio detection flags, connection flag, and DRM device. Connector callbacks implement detect, modes, mode validation, property handling, and destroy. Encoder helper callbacks implement DPMS and mode set using common GMA prepare/commit.

## Control Flow
Initialization allocates wrappers/private state, maps SDVOB to GPIOE/DDI0 and SDVOC to GPIOD/DDI1, creates a DDC bus, initializes a DVID connector and TMDS encoder, attaches them, installs helpers, and attaches the scaling property. Detection reads EDID over DDC, verifies a digital sink, and records HDMI/audio capabilities. Mode set writes sync polarity, pipe selection, and optional audio/null-packet bits to the HDMI register. DPMS toggles `HDMIB_PORT_EN`. Scaling property changes update the connector property and re-run mode set or full CRTC helper set-mode as needed.

## Dependencies
Depends on DRM EDID, connector, CRTC helper, simple encoder APIs, GMA I2C, common GMA encoder helpers, and psb register definitions.

## Integration Points
Called from `cdv_output_init()` for SDVOB/SDVOC detected as HDMI. `psb_setup_outputs()` later assigns possible CRTCs from `cdv_chip_ops.hdmi_mask`. Audio state is influenced by EDID detection but force-audio properties are implemented for DP, not here.

## Risks
The connector type is `DRM_MODE_CONNECTOR_DVID` even though the implementation names HDMI and handles HDMI audio. Lower clock rejection returns `MODE_CLOCK_HIGH` instead of low, which is semantically odd. Property handling compares by property name string and returns `-1` rather than standard errno values.

## Test/Build Signals
Runtime signals include HDMI connector creation on SDVOB/SDVOC, EDID mode enumeration, audio bit programming when EDID reports audio, DPMS port enable/disable, and scaling mode property changes while active.
