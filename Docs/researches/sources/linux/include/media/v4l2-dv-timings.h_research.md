# Research: sources/linux/include/media/v4l2-dv-timings.h

## Purpose
`v4l2-dv-timings.h` declares helper APIs for digital video timings, timing presets, timing validation/enumeration/matching, CVT/GTF detection, aspect ratio calculation, HDMI colorimetry, EDID physical-address utilities, and optional debugfs export of HDMI InfoFrames.

## Important APIs/Data Structures
The main callback type is `v4l2_check_dv_timings_fnc`, allowing drivers to add hardware-specific filtering. Core helpers include `v4l2_calc_timeperframe()`, `v4l2_valid_dv_timings()`, `v4l2_enum_dv_timings_cap()`, `v4l2_find_dv_timings_cap()`, `v4l2_find_dv_timings_cea861_vic()`, `v4l2_match_dv_timings()`, and `v4l2_print_dv_timings()`. Detection helpers are `v4l2_detect_cvt()` and `v4l2_detect_gtf()`.

`struct v4l2_hdmi_colorimetry` groups colorspace, YCbCr encoding, quantization, and transfer function. `struct v4l2_debugfs_if` stores a debugfs directory, private pointer, and read callback. InfoFrame type bits identify AVI, audio, SPD, HDMI vendor, and DRM infoframes.

## Control Flow
A driver obtains measured timings, validates them against `v4l2_dv_timings_cap`, and may map them to known CEA-861/DMT presets. Enumeration walks possible standards and filters by capability plus optional callback. Match helpers compare measured and standard timings with a pixel-clock tolerance and optional reduced-fps matching. HDMI receivers can derive colorimetry from AVI/vendor InfoFrames and expose raw InfoFrames through debugfs when enabled.

## Dependencies
The header includes `linux/debugfs.h` and `linux/videodev2.h`, and forward-declares HDMI infoframe structures. Debugfs allocation/free APIs compile to stubs when `CONFIG_DEBUG_FS` is disabled.

## Integration Points
It integrates with VIDIOC DV timing and EDID ioctls through `v4l2-ioctl.h` callbacks, with HDMI receiver drivers for colorimetry and InfoFrame reporting, and with EDID users by parsing and writing physical addresses.

## Risks
Timing calculation assumes the `v4l2_dv_timings` fields are fully and correctly populated. Reduced frame-rate matching is subtle because CVT and CEA-861 use different conditions. EDID helpers operate on byte buffers and sizes, so callers must validate buffer availability. Debugfs InfoFrame export is optional and must handle unavailable debugfs cleanly.

## Test/Build Signals
Build should cover `CONFIG_DEBUG_FS` enabled and disabled. Runtime signals include expected validation rejection/acceptance for timing capabilities, deterministic enumeration order, correct CEA-861 VIC lookup, successful CVT/GTF detection for known modes, valid aspect ratio derivation from EDID bytes, and correct physical-address validation.
