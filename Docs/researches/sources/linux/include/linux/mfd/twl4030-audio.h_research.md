# Research: sources/linux/include/linux/mfd/twl4030-audio.h

## Purpose
This header defines the TWL4030 audio submodule register map, audio/vibra bitfields, resource IDs, and small public resource-management API.

## Important APIs/data structures
Register constants cover codec mode, analog/digital microphone paths, ADC/DAC, audio/voice/BT interfaces, playback PGAs, headset/ear/handsfree outputs, APLL, DTMF, vibra, and misc controls. Bitfields define sample-rate selection, interface formats, mic bias, input enables, gain fields, pop-noise ramp delay, APLL input frequency, and vibra routing. `enum twl4030_audio_res` names shared audio power and APLL resources. APIs enable/disable resources and query MCLK.

## Control flow
Audio clients coordinate shared power/APLL state through `twl4030_audio_enable_resource()` and `twl4030_audio_disable_resource()`, then program codec registers using the constants. MCLK-dependent code queries `twl4030_audio_get_mclk()`.

## Dependencies
The header is self-contained except for standard integer types expected from kernel includes in users.

## Integration points
ASoC codec, vibra, and MFD audio resource-management code share this header. It complements `twl.h` audio platform data.

## Risks
Many fields are raw hex masks, so callers must combine sample-rate, format, and enable bits carefully. Resource enable/disable must be balanced or the APLL/power block may be disabled while still in use.

## Test/build signals
Build signals include codec/vibra users resolving resource APIs. Runtime signals include stable MCLK reporting, successful playback/capture path setup, pop/ramp behavior, and vibra enable/routing.
