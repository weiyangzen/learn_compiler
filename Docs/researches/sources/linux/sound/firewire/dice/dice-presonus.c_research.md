# Research: sources/linux/sound/firewire/dice/dice-presonus.c

## Purpose
This file provides DICE format detection for PreSonus FireStudio.

## Important APIs/Data Structures
`struct dice_presonus_spec` stores TX/RX PCM channel tables and a MIDI flag. The `dice_presonus_firesutio` spec lists two streams for low/middle rates and no high-rate channels.

## Control Flow
`snd_dice_detect_presonus_formats()` reads the CSR model ID from the unit directory, finds a matching static entry, copies PCM channel tables, and sets one MIDI port if the spec requests MIDI.

## Dependencies
The file depends on FireWire CSR iteration, DICE shared structures, and static model-to-spec mapping.

## Integration Points
The PreSonus device ID in `dice.c` uses this detector. PCM and MIDI creation consume the populated values.

## Risks
Only one model ID is listed. The spec variable name appears misspelled, but that is local and not externally visible. Unknown model IDs return `-ENODEV`.

## Test/Build Signals
Runtime signals include FireStudio detection, two PCM streams with expected channel counts at low/middle rates, one duplex MIDI port, and no advertised high-rate channels.
