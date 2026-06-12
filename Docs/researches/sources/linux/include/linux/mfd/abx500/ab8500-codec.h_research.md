# Research: sources/linux/include/linux/mfd/abx500/ab8500-codec.h

## Purpose
This header defines platform data for the audio codec portions of the ST-Ericsson AB8500. It describes analog microphone topology, microphone bias assignment, and ear common-mode voltage selection for codec child drivers.

## Important APIs and Data Structures
`enum amic_type` distinguishes single-ended and differential analog microphones. `enum amic_micbias` selects VAMIC1, VAMIC2, or an unknown bias assignment. `enum ear_cm_voltage` selects supported ear common-mode voltages: 0.95 V, 1.10 V, 1.27 V, 1.58 V, or unknown.

`struct amic_settings` groups microphone type and bias settings for mic1a, mic1b, and mic2. `struct ab8500_codec_platform_data` is the child-facing platform data containing the analog microphone settings and ear common-mode voltage.

## Control Flow
The header does not implement control flow. During board or core setup, `struct ab8500_platform_data` can point to `struct ab8500_codec_platform_data`. The codec driver consumes these values at probe time to configure analog input paths, microphone bias sources, and ear output common-mode voltage.

## Dependencies
This header is self-contained apart from standard C enum/struct support. It is referenced from the broader AB8500 platform-data contract.

## Integration Points
The main integration point is between AB8500 MFD platform data and the AB8500 audio/ASoC codec driver. Values here map board wiring decisions into codec register programming performed elsewhere.

## Risks
The enums include `UNKNOWN` sentinels for bias and common-mode voltage; codec consumers must define fallback behavior or reject invalid configuration. Platform data must match physical board wiring, especially differential versus single-ended microphones, or audio capture can be misconfigured. There is no validation helper in this header.

## Test and Build Signals
Build signals include successful compilation of AB8500 codec consumers and platform-data providers. Runtime signals include codec probe consuming non-null platform data, expected microphone bias enable behavior, correct analog capture path selection, and output common-mode programming consistent with board audio validation.
