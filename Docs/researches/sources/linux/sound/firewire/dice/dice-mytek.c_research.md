# Research: sources/linux/sound/firewire/dice/dice-mytek.c

## Purpose
This file provides DICE stream format data for the Mytek Stereo 192 DSD-DAC.

## Important APIs/Data Structures
`struct dice_mytek_spec` stores TX and RX PCM channel tables. `stereo_192_dsd_dac` specifies 8 capture channels and 4 playback channels on stream 0 for all rate modes, with no second stream.

## Control Flow
`snd_dice_detect_mytek_formats()` selects the static spec, copies channel tables into `struct snd_dice`, and clears MIDI port counts for all streams.

## Dependencies
The file depends on `dice.h` and the shared `MAX_STREAMS` and `SND_DICE_RATE_MODE_COUNT` dimensions.

## Integration Points
`dice.c` selects this detector for the Mytek model ID. PCM creation uses the populated channel tables; MIDI creation sees zero ports.

## Risks
The implementation covers only the known Mytek DAC and explicitly notes other possible Mytek DICE devices are absent. Hard-coded values may not apply to unlisted models.

## Test/Build Signals
Runtime signals include one PCM device with 8 capture and 4 playback channels across all supported rate modes and no rawmidi device.
