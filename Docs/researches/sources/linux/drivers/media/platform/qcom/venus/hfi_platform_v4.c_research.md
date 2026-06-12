# Research: sources/linux/drivers/media/platform/qcom/venus/hfi_platform_v4.c

## Purpose
`hfi_platform_v4.c` provides static capability and frequency data for HFI v4 Venus platforms. It covers full and lite variants and gives the generic platform layer codec masks, capability tables, and per-codec clock-frequency factors.

## Important APIs/Data Structures
The main data is the `caps[]` array of `struct hfi_plat_caps` for full v4 platforms and `caps_lite[]` for lite platforms. Entries cover decoder H.264, HEVC, VP8, VP9, MPEG2 and encoder H.264, HEVC, VP8 on full platforms, with reduced lite support. Each entry defines frame dimensions, macroblock limits, bitrate/framerate, maximum video cores, work modes, profile/level support, and raw HFI formats.

Frequency tables `codec_freq_data[]` and `codec_freq_data_lite[]` map V4L2 codec formats and session type to VPP, VSP, and low-power frequencies. The exported object is `const struct hfi_platform hfi_plat_v4`.

## Control Flow
`get_capabilities()` selects `caps_lite` or `caps` depending on `is_lite(core)` and returns the entry count. `get_codecs()` iterates the selected caps and ORs codec bits into encoder and decoder masks. `get_codec_freq_data()` selects the full or lite frequency table and scans for a matching format/session pair. The three frequency callbacks return the selected table field or zero.

## Dependencies
The file depends on `core.h` for platform/lite detection and on `hfi_platform.h` for data structures. It uses HFI codec, domain, capability, profile, level, buffer type, and color format constants, plus V4L2 pixel formats for the frequency table.

## Integration Points
`hfi_platform.c` returns `hfi_plat_v4` for `HFI_VERSION_4XX`. `hfi_parser.c` copies the selected capability table into `core->caps` for static platform parsing. PM/load code uses frequency callbacks through the platform wrapper to scale clocks and choose codec cores.

## Risks
Static tables can drift from firmware or hardware behavior. Lite and full variants differ materially, so an incorrect `is_lite()` result changes supported codecs, max resolution, formats, and frequencies. Capability entries use fixed array slots and counts; any count mismatch would hide or expose invalid entries. Frequency values are coarse multipliers and affect overload decisions.

## Test/Build Signals
Build signals include successful definition of `hfi_plat_v4`. Runtime signals include expected codec enumeration on v4 and v4-lite hardware, valid profile/level controls, correct UBWC/NV12 format choices, and stable clock votes during decode/encode. Missing codecs or invalid max frame sizes suggest table or variant selection errors.
