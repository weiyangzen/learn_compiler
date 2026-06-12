# Research: sources/linux/sound/firewire/dice/dice-harman.c

## Purpose
This file provides DICE format detection for the Lexicon I-ONYX FW810S.

## Important APIs/Data Structures
`snd_dice_detect_harman_formats()` fills the first TX/RX stream arrays for low and middle rate modes and sets one MIDI port each way.

## Control Flow
The detector loops over the first two rate modes, assigning 12 capture PCM channels, 10 playback PCM channels, and one MIDI port on stream 0. High-rate mode remains unsupported.

## Dependencies
The file depends on `dice.h` for shared DICE state and rate-mode constants.

## Integration Points
The Harman/Lexicon device ID in `dice.c` points to this detector. PCM and MIDI creation use the cached values.

## Risks
The hard-coded table assumes the device supports the same format at all rates up to 96 kHz. It does not probe hardware registers for validation.

## Test/Build Signals
Runtime signals include PCM constraints of 12 capture and 10 playback channels for low/middle rates, plus one duplex MIDI port.
