# Research: sources/linux/include/drm/display/drm_hdmi_helper.h

## Purpose
This header declares generic HDMI helpers for filling infoframe fields, computing mode clocks for HDMI output formats, and deriving ACR N/CTS audio clock values.

## Important APIs/data structures
- `drm_hdmi_avi_infoframe_colorimetry()` fills AVI infoframe colorimetry from connector state.
- `drm_hdmi_avi_infoframe_bars()` fills bar data from connector state.
- `drm_hdmi_infoframe_set_hdr_metadata()` fills HDMI DRM/HDR infoframe metadata from connector state.
- `drm_hdmi_avi_infoframe_content_type()` fills content-type fields.
- `drm_hdmi_compute_mode_clock()` computes TMDS character rate for a display mode, bits per component, and output color format.
- `drm_hdmi_acr_get_n_cts()` computes HDMI audio clock regeneration N/CTS values.

## Control flow
During atomic check or enable, a driver derives HDMI infoframes from the current connector state, computes TMDS rate for mode validation/programming, and calculates ACR values for the selected sample rate. HDR metadata setup can fail and returns an error code.

## Dependencies
The header includes `<linux/hdmi.h>` and forward declares DRM connector, connector state, display mode, and output color format types.

## Integration points
HDMI bridge/encoder drivers use these helpers to convert generic DRM connector state into HDMI wire metadata and hardware programming values. Audio code uses ACR calculations to program HDMI audio clocks.

## Risks
Infoframe contents must match connector state, color format, HDR metadata, and selected mode. TMDS character-rate calculation affects HDMI 2.0 scrambling/SCDC decisions and mode validation. ACR values must match hardware and sample rate or audio playback can drift/fail.

## Test/build signals
Build signals include HDMI drivers compiling with the helper prototypes. Runtime signals include correct AVI/HDR infoframes on analyzers or sink behavior, accurate TMDS-rate based mode validation, and stable HDMI audio at supported sample rates.
