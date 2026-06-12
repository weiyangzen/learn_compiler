# Research: sources/linux/drivers/media/platform/qcom/venus/hfi_platform_v6.c

## Purpose
`hfi_platform_v6.c` provides static capability and frequency data for HFI v6/Iris2 Venus platforms and connects v6 to the platform-specific buffer requirement calculator.

## Important APIs/Data Structures
The `caps[]` array defines v6 decode support for H.264, HEVC, VP8, VP9, MPEG2 and encode support for H.264, HEVC, VP8. The table includes higher maximum dimensions and macroblock rates than v4 for several codecs, 8-bit and 10-bit output formats, UBWC formats, rate-control capabilities, B-frame/LTR/QP capabilities, rotation, blur, and color-space conversion entries.

The `codec_freq_data[]` table maps V4L2 pixel formats/session types to VPP, VSP, and low-power frequencies. The exported `hfi_plat_v6` platform object installs frequency callbacks, codec/capability callbacks, and `.bufreq = hfi_plat_bufreq_v6`.

## Control Flow
`get_capabilities()` returns no static caps for lite variants; otherwise it returns `caps[]` and its entry count. `get_codecs()` similarly returns early for lite variants, and otherwise publishes v6 encoder and decoder codec masks with count 8. `get_codec_freq_data()` scans `codec_freq_data[]` unless the core is lite. The frequency callbacks select individual fields from the matched row.

## Dependencies
This file depends on `core.h`, `hfi_platform.h`, HFI capability/profile/format constants, V4L2 pixel formats, and the v6 buffer sizing implementation declared in `hfi_plat_bufs.h`.

## Integration Points
`hfi_platform.c` selects `hfi_plat_v6` for `HFI_VERSION_6XX`. `hfi_parser.c` uses its capabilities callback for static parser initialization. Buffer sizing integrates through `hfi_plat_bufreq_v6()`, allowing helper code to request platform-calculated buffer requirements for v6. PM helpers consume frequency callbacks for OPP votes and core placement.

## Risks
The lite path returns no caps/codecs, so callers must have an alternate capability source for those platforms. The static count in `get_codecs()` must match the table entries actually exposed. High-resolution limits and 10-bit UBWC support are encoded manually, making table drift a risk. Unsupported VP8 masking for Iris2.1 is handled in the common platform layer, not this table.

## Test/Build Signals
Build signals include successful linkage with `hfi_plat_bufreq_v6`. Runtime signals include populated v6 codec lists, correct 8K-capable frame size enumeration where supported, VP9 minimum buffer behavior, successful v6 internal buffer allocation, and nonzero per-codec frequency data for PM scaling.
