# Research: sources/linux/sound/firewire/dice/dice-focusrite.c

## Purpose
This file supplies a special DICE format detector for the Focusrite Saffire Pro 40 variant based on TCD3070-CH.

## Important APIs/Data Structures
`snd_dice_detect_focusrite_pro40_tcd3070_formats()` writes fixed PCM and MIDI counts into the first DICE stream for low and middle rate modes.

## Control Flow
The detector populates 20 TX/RX PCM channels plus one MIDI port at low rate and 16 TX/RX PCM channels plus one MIDI port at middle rate. It does not populate high-rate formats.

## Dependencies
The file depends on `dice.h` for `struct snd_dice` and rate-mode array layout.

## Integration Points
`dice.c` selects this detector for the Focusrite model whose GUID model field is not standard for DICE category matching.

## Risks
The fixed table intentionally bypasses the TCAT extension protocol. If a device variant differs, PCM constraints will be wrong.

## Test/Build Signals
Runtime signals include one PCM device exposing 20 channels at low rates, 16 at middle rates, MIDI port creation, and no advertised high-rate PCM for this detector.
