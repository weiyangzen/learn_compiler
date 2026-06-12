# Research: sources/linux/sound/firewire/dice/dice-teac.c

## Purpose
This file provides DICE format detection for Tascam/TEAC IF-FW/DM MkII devices.

## Important APIs/Data Structures
`snd_dice_detect_teac_formats()` reads TX and RX stream counts and fills low/middle rate PCM channel tables with 16 channels per available stream. MIDI is assigned to stream 0 in both directions.

## Control Flow
The detector reads `TX_NUMBER`, populates TX stream 0 and optionally stream 1, then reads `RX_NUMBER` and populates RX stream 0 and optionally stream 1. High-rate mode remains unused.

## Dependencies
The file depends on DICE transaction reads and shared DICE stream arrays.

## Integration Points
The TEAC-specific FireWire ID in `dice.c` uses this detector. PCM creation exposes one or two devices depending on reported stream counts.

## Risks
The detector assumes every reported stream has 16 PCM channels at low and middle modes. Devices with different firmware layout would get incorrect constraints.

## Test/Build Signals
Runtime signals include one or two PCM streams with 16 channels at 44.1/48 and 88.2/96 kHz, plus one duplex MIDI port on stream 0.
