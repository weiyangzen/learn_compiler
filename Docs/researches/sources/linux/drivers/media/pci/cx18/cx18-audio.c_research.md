# Research: sources/linux/drivers/media/pci/cx18/cx18-audio.c

## Purpose
Selects the cx18 audio input/output routing according to current card settings, including external muxers, audio-control subdevices, and the CX23418 internal AI1 mux.

## Important APIs/Data Structures
Exports `cx18_audio_set_io`. Important constants define `CX18_AUDIO_ENABLE`, the AI1 mux mask, and mux selections for I2S1, I2S2, and the internal 843 I2S path.

## Control Flow
The function selects radio or normal card audio input, routes any external mux subdevice, calls audio-control hardware via `cx18_call_hw_err`, reads the internal audio-enable register, computes the desired AI1 mux bits from the selected input, optionally toggles to a different mux first to force hardware recognition, and writes the final mux value with expected-mask verification.

## Dependencies
Depends on cx18 card descriptions, cx18 register I/O helpers, V4L2 subdevice audio routing, and cx18 input flags such as `CX18_F_I_RADIO_USER`.

## Integration Points
Called by higher-level cx18 input/routing changes so audio follows the selected tuner/radio/line input. It bridges board-specific mux descriptions with internal encoder register routing.

## Risks
The internal mux is noted as needing subdev abstraction. If the requested mux bits already match, the code deliberately toggles through another route; wrong fallback selection could cause audible glitches or routing failure. Hardware-control subdevice errors abort before internal mux programming.

## Test/Build Signals
Runtime validation includes switching TV/radio/line inputs and verifying audio capture source changes correctly. Register write expectation failures or `cx18_call_hw_err` return values are key diagnostics.
