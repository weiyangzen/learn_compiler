# Research: sources/linux/sound/usb/6fire/midi.h

## Purpose
Declares the 6Fire MIDI runtime and lifecycle entry points.

## Important APIs/data structures
Defines `struct midi_runtime` containing the owning chip, ALSA rawmidi instance, input/output substreams, locks, output URB, output serial, output buffer, and `in_received` callback.

## Control flow
No implementation flow. The header defines the state that `midi.c` mutates and that `comm.c` calls for inbound MIDI delivery.

## Dependencies
Includes `common.h`, which supplies USB/ALSA basics and forward declarations.

## Integration points
`chip.c` creates/destroys the runtime. `comm.c` reads `chip->midi` and invokes `midi_runtime->in_received` when MIDI packets arrive.

## Risks
Some fields (`in_active`, `buffer_offset`) are declared but not materially used by current implementation, so consumers should not infer behavior from them. Inbound callback must be initialized before comm can deliver MIDI to it.

## Test/build signals
Build signal is type compatibility among `midi.c`, `comm.c`, and `chip.c`. Runtime signal is stable input/output under concurrent rawmidi triggers.
