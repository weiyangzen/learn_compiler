# Research: sources/linux/drivers/media/v4l2-core/v4l2-dv-timings.c

## Purpose
This file implements V4L2 digital-video timing helpers. It exposes a preset timing table, validates and matches BT.656/1120-style timings, detects CVT and GTF modes from measured sync information, derives frame intervals and aspect ratios, maps HDMI InfoFrame colorimetry into V4L2 color fields, handles EDID/CEC physical addresses, and optionally creates debugfs entries for HDMI-related InfoFrames.

## Important APIs/data structures
- `v4l2_dv_timings_presets[]` is the exported preset list of common CEA and DMT modes.
- `v4l2_valid_dv_timings()`, `v4l2_enum_dv_timings_cap()`, `v4l2_find_dv_timings_cap()`, `v4l2_find_dv_timings_cea861_vic()`, and `v4l2_match_dv_timings()` validate, enumerate, normalize, and compare timings against `struct v4l2_dv_timings_cap`.
- `v4l2_print_dv_timings()`, `v4l2_dv_timings_aspect_ratio()`, and `v4l2_calc_timeperframe()` provide diagnostics and derived geometry/frame-rate values.
- `v4l2_detect_cvt()` and `v4l2_detect_gtf()` reconstruct standardized timings from measured frame height, horizontal frequency, sync width, polarity, and interlace state.
- `v4l2_calc_aspect_ratio()` interprets EDID physical size/aspect bytes.
- `v4l2_hdmi_rx_colorimetry()` maps AVI/vendor InfoFrame colorimetry to `struct v4l2_hdmi_colorimetry`.
- `v4l2_num_edid_blocks()`, `v4l2_get_edid_phys_addr()`, `v4l2_set_edid_phys_addr()`, `v4l2_phys_addr_for_input()`, and `v4l2_phys_addr_validate()` handle EDID block counts and CEC physical-address derivation.
- Under `CONFIG_DEBUG_FS`, `v4l2_debugfs_if_alloc()` and `v4l2_debugfs_if_free()` create/remove `infoframes` debugfs files backed by a caller-supplied read callback.

## Control flow
Preset-based enumeration iterates `v4l2_dv_timings_presets[]`, filters each entry through `v4l2_valid_dv_timings()`, and returns the requested valid index. Find-by-capability first validates the caller-provided timing, then searches presets for a close match within pixel-clock tolerance and preserves reduced-FPS flags when the selected preset supports them.

CVT detection validates the sync range and polarity, distinguishes normal blanking, reduced blanking, and reduced blanking v2, derives image height, derives aspect-based image width, computes horizontal blanking and pixel clock, fills a temporary `struct v4l2_dv_timings`, and accepts it only if the result passes `v4l2_valid_dv_timings()`. GTF detection follows the same shape but uses GTF-specific formulas and aspect input because GTF does not encode aspect in the measured sync the same way.

HDMI colorimetry starts from sRGB/full-range defaults, checks whether the mode is consumer-electronics video and whether the active height is SDTV, then branches on RGB versus YCbCr and on base/extended colorimetry. EDID helpers read or modify fixed offsets and use CEC helper APIs to locate source physical-address bytes before updating checksums.

## Dependencies
The file depends on V4L2 timing definitions, HDMI InfoFrame definitions, rational approximation helpers, 64-bit math helpers, CEC EDID helpers, and debugfs when enabled. It exports GPL helper symbols to receiver, bridge, and HDMI-related V4L2 drivers.

## Integration points
Video receivers use these helpers after detecting syncs or reading EDID. Bridge drivers use the validation/enumeration functions behind `VIDIOC_ENUM_DV_TIMINGS`, `VIDIOC_QUERY_DV_TIMINGS`, and `VIDIOC_DV_TIMINGS_CAP` callbacks. HDMI receiver drivers can expose debugfs InfoFrame files through the debugfs allocation helper and can use colorimetry mapping to populate V4L2 format fields.

## Risks
Timing math is sensitive to integer truncation, reduced-blanking variants, interlaced half-line accounting, and pixel-clock tolerance. Incorrect caps can reject valid modes or accept unsupported modes. EDID mutation updates only the affected block checksum; callers must pass complete enough EDID data. The source snapshot contains duplicated text in comments and a duplicated assignment line in the BT.2020 RGB colorimetry branch; the duplicated assignment is harmless behaviorally but is a maintenance signal.

## Test/build signals
Build signals include `CONFIG_DEBUG_FS` and availability of HDMI/CEC headers. Functional validation should cover preset enumeration, tolerance matching, CVT/GTF detection for progressive and interlaced modes, reduced-FPS handling, EDID block override data, CEC physical-address validation, and colorimetry mapping for RGB, YCbCr, SDTV, HDTV, and extended colorimetry cases.
