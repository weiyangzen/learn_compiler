# Research: sources/linux/sound/soc/qcom/qdsp6/q6dsp-common.c

## Purpose
`q6dsp-common.c` provides shared audio channel helper functions for qdsp6 drivers. It maps a channel count to DSP PCM channel positions and maps HDMI channel counts to CEA-861 channel allocation values.

## Important APIs and Data Structures
`q6dsp_map_channels()` fills an `u8 ch_map[PCM_MAX_NUM_CHANNEL]` for 1, 2, 3, 4, 5, 6, or 8 channels. `q6dsp_get_channel_allocation()` returns HDMI Audio InfoFrame channel-allocation codes for 2 through 8 channels. Both are exported GPL symbols.

The channel constants and array size come from `q6dsp-common.h`.

## Control Flow
Both helpers are switch statements. `q6dsp_map_channels()` first zeroes the full channel map, then populates known speaker positions and returns `-EINVAL` for unsupported counts. `q6dsp_get_channel_allocation()` selects the HDMI allocation code and returns `-EINVAL` for unsupported channel counts.

## Dependencies
The file depends on kernel string helpers, errno, module infrastructure, and `q6dsp-common.h`.

## Integration Points
Legacy `q6asm.c` uses `q6dsp_map_channels()` for PCM and capture encoder format blocks. `q6apm-lpass-dais.c` uses `q6dsp_get_channel_allocation()` for HDMI/DP back-end configuration. Any qdsp6 file needing canonical channel maps can include the header.

## Risks
Seven-channel PCM mapping is not implemented even though HDMI allocation supports seven channels. Channel order is DSP ABI specific and must not be changed casually. Invalid channel counts fail early, so callers must propagate `-EINVAL` to userspace or machine-driver setup.

## Test and Build Signals
Build signals are exported symbol resolution. Unit-style validation can check all supported channel counts and expected `-EINVAL` for unsupported values. Runtime signals include successful PCM media-format setup and HDMI channel-allocation setup.
