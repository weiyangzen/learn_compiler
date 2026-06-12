# Research: sources/linux/sound/core/pcm_iec958.c

## Purpose
`pcm_iec958.c` creates and fills IEC958/S/PDIF consumer channel-status bytes for PCM runtimes or hardware-parameter sets. It provides defaults with unspecified rate/word-length fields and helpers that replace those unspecified bits from ALSA PCM rate and sample-width information.

## Important APIs and Data Structures
- `snd_pcm_create_iec958_consumer_default()` initializes a consumer channel-status buffer.
- `fill_iec958_consumer()` maps rate and sample width into IEC958 AES status fields.
- `snd_pcm_fill_iec958_consumer()` fills an existing buffer from `struct snd_pcm_runtime`.
- `snd_pcm_fill_iec958_consumer_hw_params()` fills an existing buffer from `struct snd_pcm_hw_params`.
- `snd_pcm_create_iec958_consumer()` and `snd_pcm_create_iec958_consumer_hw_params()` combine default creation and fill.

## Control Flow
Default creation requires at least four bytes, clears the buffer, sets consumer/not-copyright/no-emphasis/general/source/channel/clock fields, marks sample frequency as not identified, and marks word length as not identified when byte 4 exists.

The fill helper only writes frequency when byte 3 is still `FS_NOTID`, and only writes word length when byte 4 exists and is still `WORDLEN_NOTID`. It accepts standard IEC958 rates from 32 kHz through 192 kHz and widths 16, 18, 20, 24, and 32 bits, treating 32-bit samples as 24-bit IEC958 audio width.

## Dependencies
- IEC958 bit definitions from `<sound/asoundef.h>`.
- ALSA PCM runtime and hw params helpers from `<sound/pcm.h>` and `<sound/pcm_params.h>`.
- Exported symbols are intended for PCM and digital-audio drivers.

## Integration Points
- Digital output drivers use these helpers when programming S/PDIF or HDMI IEC958 channel-status bytes.
- Runtime-based helpers use `runtime->rate` and `snd_pcm_format_width(runtime->format)`.
- Hw-param helpers use `params_rate()` and `params_width()`.

## Risks
- Unsupported rates or sample widths return `-EINVAL`; callers must handle formats outside the IEC958 mapping.
- Fill helpers preserve already-specified frequency or word-length bits, so caller-provided defaults can intentionally override ALSA-derived values.
- Buffers shorter than five bytes cannot receive word-length information.
- The file only handles consumer channel status, not professional AES3 status layouts.

## Test and Build Signals
- Build with ALSA PCM core and IEC958 definitions.
- Unit-style validation can cover all supported rates, supported widths, short buffers, pre-filled non-`NOTID` fields, and invalid inputs.
- Driver-level tests should confirm generated channel-status bytes match the programmed digital transmitter state.
