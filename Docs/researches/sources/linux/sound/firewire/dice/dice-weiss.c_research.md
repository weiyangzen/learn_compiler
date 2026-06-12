# Research: sources/linux/sound/firewire/dice/dice-weiss.c

## Purpose
This file provides DICE format tables for Weiss FireWire audio devices.

## Important APIs/Data Structures
`struct dice_weiss_spec` stores TX/RX PCM channel tables. Static specs cover multiple 2-channel models and AFI1, which uses 24/16/8 channels across low/middle/high modes.

## Control Flow
`snd_dice_detect_weiss_formats()` reads the CSR model ID, finds a matching static entry, and copies TX/RX PCM channel tables into `struct snd_dice`. It does not set MIDI ports.

## Dependencies
The file depends on FireWire CSR iteration and DICE shared stream arrays.

## Integration Points
Multiple Weiss model IDs in `dice.c` select this detector. PCM creation uses the copied channel tables; MIDI creation skips devices because no MIDI ports are set.

## Risks
Several models share identical 2-channel tables. Unknown model IDs fail probe with `-ENODEV`. Comments contain minor spelling issues but do not affect behavior.

## Test/Build Signals
Runtime signals include correct two-channel or AFI1 multichannel PCM constraints across all supported rate modes and no rawmidi device.
