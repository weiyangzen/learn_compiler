# Research: sources/linux/sound/firewire/dice/dice-tcelectronic.c

## Purpose
This file provides stream format tables for TC Electronic DICE devices.

## Important APIs/Data Structures
`struct dice_tc_spec` contains TX/RX PCM channel tables and a MIDI flag. Static specs cover Desktop Konnekt 6, Impact Twin, Konnekt 8, Konnekt 24D, Konnekt Live, Studio Konnekt 48, and Digital Konnekt x32.

## Control Flow
`snd_dice_detect_tcelectronic_formats()` reads the CSR model ID, finds the matching static spec, copies TX/RX channel tables, and sets one MIDI port on stream 0 when applicable.

## Dependencies
The file depends on FireWire CSR iteration and DICE shared structures.

## Integration Points
Several TC Electronic model IDs in `dice.c` use this detector. PCM and MIDI creation consume its tables.

## Risks
Unknown TC model IDs return `-ENODEV`. Format data is hard-coded and not validated against current hardware registers.

## Test/Build Signals
Runtime signals include model-specific PCM channel constraints and MIDI device creation only for specs with `has_midi`.
