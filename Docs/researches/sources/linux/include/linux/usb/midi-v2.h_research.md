# Research: sources/linux/include/linux/usb/midi-v2.h

## Purpose
Defines USB MIDI 2.0 class constants and descriptor structures used by MIDI function and host-side code.

## Important APIs/Data Structures
The header covers MIDI 2.0 class-specific descriptor subtypes, group terminal block metadata, endpoint companion information, protocol IDs, and packed descriptor layouts for parsing or emitting USB MIDI 2.0 descriptors.

## Control Flow
Drivers parse MIDI 2.0 descriptors during enumeration or build them during gadget setup. Group terminal block descriptors describe MIDI groups and protocol capabilities that higher-level ALSA or gadget code maps to MIDI endpoints.

## Dependencies
Depends on USB audio/MIDI class specifications and fixed-width packed descriptor types.

## Integration Points
Integrates USB MIDI 2.0 devices or functions with ALSA rawmidi/UMP-facing logic and USB descriptor handling.

## Risks
Packed descriptor sizes and protocol constants are wire ABI. Incorrect group counts, block IDs, or descriptor lengths can break enumeration or expose wrong MIDI topology.

## Test/Build Signals
Signals include descriptor-size checks, enumeration by a MIDI 2.0 host, ALSA endpoint creation, and validation with devices advertising multiple group terminal blocks.
