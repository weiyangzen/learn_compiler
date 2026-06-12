# Research: sources/linux/drivers/gpu/drm/display/drm_hdmi_helper.c

## Purpose

This file contains generic HDMI helper routines for infoframe field population, TMDS character-rate calculation, and audio clock regeneration values. It translates DRM connector state into HDMI DRM/AVI infoframe fields and provides shared N/CTS selection for HDMI audio.

## Important APIs/Data Structures

- `drm_hdmi_infoframe_set_hdr_metadata()` copies userspace HDR metadata from a connector state into an HDMI DRM infoframe.
- `drm_hdmi_avi_infoframe_colorimetry()`, `drm_hdmi_avi_infoframe_bars()`, and `drm_hdmi_avi_infoframe_content_type()` fill specific AVI infoframe fields from DRM connector properties.
- `drm_hdmi_compute_mode_clock()` returns the TMDS character rate for a mode, bpc, and output color format.
- `drm_hdmi_acr_get_n_cts()` returns HDMI audio clock-regeneration N and CTS values for a TMDS character rate and sample rate.
- `hdmi_colorimetry_val[]` maps DRM colorimetry enums to HDMI colorimetry, extended colorimetry, and ACE bit fields.
- `hdmi_acr_n_cts[]` stores HDMI 1.4b table values for common TMDS clocks and 32 kHz, 44.1 kHz, and 48 kHz audio families.

## Control Flow

- HDR metadata setup validates input pointers, checks that connector HDR metadata exists, initializes the HDMI DRM infoframe, then copies EOTF, metadata type, primaries, white point, luminance, MaxFALL, and MaxCLL fields.
- AVI helpers map DRM state fields directly into HDMI infoframe fields for colorimetry, TV margins, and content type.
- TMDS clock computation starts from pixel clock in Hz, rejects non-8 bpc VIC 1, normalizes YCbCr 4:2:2 to 8 bpc for clock purposes, halves the clock for YCbCr 4:2:0, doubles double-clock modes, and scales by bpc over 8.
- ACR lookup rounds the TMDS rate to kHz, finds an exact table entry or falls back to the first "Other" entry, selects the audio family by sample-rate divisibility, multiplies N for higher rates, and computes CTS when the table does not provide it.

## Dependencies

- Infoframe structures and packing behavior are provided by the kernel HDMI helpers reached through DRM display headers.
- Connector state, display info, modes, EDID helpers, and DRM properties come from DRM core headers.
- HDR metadata uses `struct hdr_output_metadata` stored in the connector state's property blob.
- Arithmetic relies on kernel rounding helpers such as `DIV_ROUND_CLOSEST_ULL()`.

## Integration Points

- `drm_hdmi_state_helper.c` uses these helpers while validating HDMI connector state and generating AVI/HDR infoframes.
- HDMI drivers can call `drm_hdmi_compute_mode_clock()` in mode validation or hardware programming to derive the TMDS character rate.
- ALSA/HDMI audio paths can call `drm_hdmi_acr_get_n_cts()` to program audio clock regeneration registers.
- Userspace connector properties for HDR metadata, colorspace, content type, and TV margins feed the infoframe helpers through atomic connector state.

## Risks

- HDR EOTF support is only debug-logged when unsupported by the sink; this helper still fills the infoframe, so policy enforcement must happen elsewhere if required.
- Colorimetry ACE values are not fully represented because the comment notes that ACE support would need extension in the HDMI infoframe structure.
- `drm_hdmi_compute_mode_clock()` returns 0 for invalid combinations, so callers must treat 0 as an error and not as a usable clock.
- ACR table matching is exact after kHz rounding. Non-standard clocks fall back to computed CTS, which may differ from sink-specific preferred values.
- VIC 1 is forced to 8 bpc by spec logic; drivers requesting deep color for that mode will fail clock computation.

## Test/Build Signals

- Build signal: exported helpers must compile with DRM connector, EDID, modes, property, and HDMI infoframe support.
- Computation signal: known clocks such as 25.175 MHz, 74.25 MHz, 148.5 MHz, 297 MHz, and 594 MHz should return documented ACR N/CTS values for common sample rates.
- Mode signal: YCbCr 4:2:0 should halve the TMDS character rate, YCbCr 4:2:2 should ignore bpc above 8 for clock scaling, and VIC 1 with bpc other than 8 should return 0.
- Infoframe signal: generated AVI/HDR fields should validate with HDMI infoframe decoders or `edid-decode` when used by the HDMI state helper.
