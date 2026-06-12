# Research: sources/linux/include/sound/madera-pdata.h

## Purpose
This header defines platform data for Cirrus Logic Madera codec drivers. It describes board-specific audio interface clocking, digital microphone references, input modes, output mono wiring, and PDM speaker formatting.

## Important APIs/Data Structures
Constants define maximum counts for inputs, muxed channels, outputs, AIFs, PDM speakers, and DSPs. `struct madera_codec_pdata` contains `max_channels_clocked`, `dmic_ref`, two-dimensional `inmode`, `out_mono`, `pdm_fmt`, and `pdm_mute` arrays.

## Control Flow
Board data or firmware translation fills `madera_codec_pdata` before codec probe. The codec driver reads these fields while configuring AIF clocks, ADC input modes, DMIC supply references, output routing, and PDM speaker behavior.

## Dependencies
The header includes Linux fixed-width and boolean types from `linux/types.h`. It does not include codec register definitions; field values are interpreted by the Madera codec driver and datasheet-specific constants.

## Integration Points
It is consumed by Madera codec platform/ASoC drivers and board files or firmware glue that describe physical audio wiring.

## Risks
Array indices encode hardware signal numbering, so off-by-one or channel-order mistakes can misconfigure inputs/outputs. Datasheet-specific enum values are not defined here, so producers must use values compatible with the target codec.

## Test/Build Signals
Build signals are Madera codec users compiling. Runtime signals include correct DMIC operation, input capture modes, mono output routing, PDM speaker behavior, and AIF clock generation for the board wiring.
