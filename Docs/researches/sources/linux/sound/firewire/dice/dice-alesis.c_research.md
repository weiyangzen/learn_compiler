# Research: sources/linux/sound/firewire/dice/dice-alesis.c

## Purpose
This file provides stream format detection for Alesis DICE devices.

## Important APIs/Data Structures
Static tables describe iO14 and iO26 TX PCM channel counts across low, middle, and high rate modes. `snd_dice_detect_alesis_formats()` chooses a table based on current TX audio count. `snd_dice_detect_alesis_mastercontrol_formats()` hard-codes MasterControl channel and MIDI counts.

## Control Flow
The iO detector reads `TX_NUMBER_AUDIO`; smaller counts select the iO14 table, otherwise the iO26 table. It fills RX channel counts with 8 channels for all modes and sets one MIDI port. The MasterControl detector directly populates both streams and sets two MIDI ports.

## Dependencies
The file depends on DICE transaction reads, DICE stream mode constants, and shared `struct snd_dice` arrays.

## Integration Points
`dice.c` references these detectors in the FireWire ID table. PCM and MIDI creation later consume the populated arrays.

## Risks
Detection assumes the initial TX channel count distinguishes iO14 from iO26. No dynamic validation is done for the hard-coded MasterControl table.

## Test/Build Signals
Runtime signals include correct channel constraints for Alesis devices and MIDI device creation with expected port counts.
