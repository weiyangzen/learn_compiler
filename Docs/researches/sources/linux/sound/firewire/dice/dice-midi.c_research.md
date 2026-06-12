# Research: sources/linux/sound/firewire/dice/dice-midi.c

## Purpose
This file creates and operates ALSA rawmidi devices for MIDI ports embedded in DICE AM824 streams.

## Important APIs/Data Structures
Rawmidi ops wrap stream open/close and MIDI trigger handling. `snd_dice_create_midi()` computes maximum input/output MIDI ports across the supported DICE streams and creates one duplex rawmidi device when needed.

## Control Flow
Open takes the stream lock, reserves duplex resources at the current rate, increments `substreams_counter`, and starts duplex streams. Close decrements the counter, stops streams if no users remain, and releases the lock. Trigger callbacks attach/detach substreams to the first TX or RX AMDTP stream.

## Dependencies
The file depends on ALSA rawmidi APIs, DICE stream lifecycle helpers, AM824 MIDI trigger support, and shared DICE lock state.

## Integration Points
It shares the DICE AMDTP domain with PCM. Format detectors determine whether MIDI devices are created and how many substreams appear.

## Risks
DICE documents MIDI on the first isochronous stream; triggers always use stream index 0. Incorrect detector MIDI counts can expose nonfunctional ports.

## Test/Build Signals
Runtime signals include rawmidi device creation for devices with MIDI, successful open/start/close cycles, and MIDI byte flow through AM824 callbacks.
