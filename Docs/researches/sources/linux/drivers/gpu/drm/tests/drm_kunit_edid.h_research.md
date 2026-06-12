# Research: sources/linux/drivers/gpu/drm/tests/drm_kunit_edid.h

## Purpose
This header provides static EDID byte arrays for DRM KUnit tests, especially HDMI state helper tests. Each array is documented with an `edid-decode` transcript so tests can rely on precise display capabilities without generating EDID at runtime.

## Important APIs/data structures
- `test_edid_dvi_1080p` describes a DVI-style 1080p display without CTA HDMI extension data.
- `test_edid_hdmi_1080p_rgb_max_100mhz`, `test_edid_hdmi_1080p_rgb_max_200mhz`, and `test_edid_hdmi_1080p_rgb_max_340mhz` vary CTA HDMI maximum TMDS clock information.
- `test_edid_hdmi_1080p_rgb_max_200mhz_hdr` includes HDR static metadata signaling.
- `test_edid_hdmi_1080p_rgb_yuv_dc_max_200mhz`, `test_edid_hdmi_1080p_rgb_yuv_dc_max_340mhz`, `test_edid_hdmi_1080p_rgb_yuv_4k_yuv420_dc_max_200mhz`, and `test_edid_hdmi_4k_rgb_yuv420_dc_max_340mhz` cover YCbCr, deep-color, YUV420, and 4K mode combinations.

## Control flow
The header has no executable control flow. Test code passes the arrays and `ARRAY_SIZE()` lengths into EDID allocation/parsing helpers, which populate connector display information and mode lists. The embedded decode comments document why a fixture should produce a given mode set, TMDS limit, color format, or HDR capability.

## Dependencies
Consumers depend on DRM EDID parsing APIs such as `drm_edid_alloc()`, `drm_edid_connector_update()`, and `drm_edid_connector_add_modes()`. The header itself only requires inclusion in C files that can store static byte arrays and has an include guard.

## Integration points
The arrays are integration fixtures for HDMI and connector-mode tests. They translate raw EDID bytes into display-info fields such as `max_tmds_clock`, YCbCr format support, deep-color support, CTA video modes, preferred timing, and HDR metadata property availability.

## Risks
Because the fixtures are raw bytes, small edits can silently invalidate checksums or change parsed capabilities. Some fixtures intentionally encode unusual or invalid combinations, such as a 100 MHz maximum TMDS clock with a 148.5 MHz timing, so tests must distinguish intentional negative data from accidental corruption.

## Test/build signals
The header is validated indirectly by the KUnit suites that include it. Build failures would usually show missing symbol/include issues, while runtime test failures often indicate changed EDID parser behavior, changed HDMI policy, or altered fixture bytes.
