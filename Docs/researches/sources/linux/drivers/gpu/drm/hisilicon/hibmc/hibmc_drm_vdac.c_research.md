# Research: sources/linux/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_vdac.c

## Purpose
- Implements the hibmc VGA/VDAC connector and encoder path.
- Provides EDID-based mode enumeration with fallback modes and enables panel/VDAC output bits during mode set.

## Important APIs/Data Structures
- `hibmc_connector_get_modes()` reads EDID over the hibmc DDC adapter, updates connector EDID state, adds modes, and falls back to no-EDID modes with 1024x768 preferred.
- `hibmc_connector_destroy()` removes the DDC adapter and cleans up the connector.
- Connector helper funcs use EDID/DDC detection and mode enumeration; connector funcs provide fill, destroy, and atomic state hooks.
- `hibmc_encoder_mode_set()` sets display-control bits for panel power/data/enable/bias.
- Public `hibmc_vdac_init()` creates DDC, initializes the DAC encoder and VGA connector, attaches them, and enables connect/disconnect polling.

## Control Flow
- Initialization creates the DDC bus first, then the encoder, helper, connector-with-DDC, connector helper, and encoder attachment.
- Mode enumeration tries EDID first; if no usable modes are found, it adds generic modes bounded by mode_config max width/height and marks 1024x768 preferred.
- Encoder mode set writes the panel/display enable bits to `HIBMC_DISPLAY_CONTROL_HISILE`.
- Error paths remove the DDC adapter if encoder or connector initialization fails.

## Dependencies
- Depends on DRM EDID/probe/simple KMS helpers, atomic connector helpers, the hibmc DDC implementation, and register definitions.
- Uses `struct hibmc_vdac` embedded in `struct hibmc_drm_private`.

## Integration Points
- Always initialized by `hibmc_kms_init()` as the VGA-compatible output.
- Shares the CRTC with DP; clone masks are computed after both encoders are initialized.
- Consumes the bit-banged I2C adapter from `hibmc_drm_i2c.c` for EDID/DDC.

## Risks
- Connector destroy owns DDC deletion, while initialization error paths also delete DDC; ordering must avoid double deletion.
- Fallback no-EDID modes can expose modes that the CRTC later rejects through its mode-valid table.
- Output enable is done in mode_set only and does not implement richer DPMS/power sequencing for analog outputs.

## Test/Build Signals
- Build verifies connector/encoder helper signatures and DDC adapter plumbing.
- Runtime validation includes VGA EDID reads, fallback mode listing without EDID, hotplug polling, and successful scanout through the VDAC path.
