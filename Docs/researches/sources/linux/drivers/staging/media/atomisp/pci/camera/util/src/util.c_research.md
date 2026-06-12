# Research: sources/linux/drivers/staging/media/atomisp/pci/camera/util/src/util.c

## Purpose
Implements CSS utility validation, input-format classification, and bits-per-pixel lookup.

## Important APIs/Data Structures
Implements all helpers from `ia_css_util.h`, using `atomisp_input_format`, `ia_css_frame_info`, `ia_css_stream_config`, and `ia_css_resolution`.

## Control Flow
`ia_css_util_input_format_bpp()` maps stream formats to bit depth with special RAW14/RAW16 handling for two pixels per clock. VF validation calls frame-info checks and enforces max VF width. Resolution validation rejects zero dimensions and odd widths. Input validation checks effective resolution and optional RAW/YUV requirements.

## Dependencies
Depends on `ia_css_util.h`, `ia_css_frame.h`, `assert_support.h`, `math_support.h`, and `ia_css_binary.h`.

## Integration Points
Feeds pipe binary descriptor setup, pipe utility bit-depth lookup, and stream configuration validation.

## Risks
`RGB_565` returns `65`, likely a legacy encoding or typo that callers must understand. RAW14/RAW16 are classified as not valid ISP input despite bit-depth support.

## Test/Build Signals
Build catches enum/type changes. Tests should cover every input format, VF max-width rejection, zero/odd resolution rejection, and RAW/YUV validation flags.
