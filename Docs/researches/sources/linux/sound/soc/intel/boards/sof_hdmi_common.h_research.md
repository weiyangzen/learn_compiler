# Research: sources/linux/sound/soc/intel/boards/sof_hdmi_common.h

## Purpose
This header defines the small shared HDMI state used by Intel SOF machine drivers that expose iDisp HDMI links.

## Important APIs and Data Structures
`IDISP_CODEC_MASK` identifies the codec-mask bit used to detect HDA iDisp codec presence. `struct sof_hdmi_private` stores the captured HDMI ASoC component pointer and a boolean indicating whether a real iDisp codec is present.

## Control Flow
The header has no runtime flow. Machine-driver HDMI DAI `init` callbacks populate `hdmi_comp`, and late-probe helpers test `idisp_codec` and `hdmi_comp`.

## Dependencies
It depends only on ASoC declarations from `sound/soc.h`.

## Integration Points
`sof_board_helpers.h` and `sof_sdw_common.h` embed `struct sof_hdmi_private` in their private contexts. Multiple board drivers compare `mach_params.codec_mask` with `IDISP_CODEC_MASK`.

## Risks
The local definition of `IDISP_CODEC_MASK` is duplicated in some older board files. Divergence would cause inconsistent HDMI detection. Callers must not use `hdmi_comp` before the HDMI backend init has run.

## Test and Build Signals
Build signals are include success and consistent use of the struct across helper modules. Runtime signal is HDMI late-probe behavior matching the platform codec mask.
