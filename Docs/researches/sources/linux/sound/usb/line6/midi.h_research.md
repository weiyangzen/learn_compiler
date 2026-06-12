# Research: sources/linux/sound/usb/line6/midi.h

## Purpose
`midi.h` defines the Line 6 MIDI subsystem state and declares MIDI initialization/receive APIs.

## Important APIs/data structures
It defines `MIDI_BUFFER_SIZE` and `struct snd_line6_midi`, which stores the parent `usb_line6`, active rawmidi input/output substreams, active send URB count, a spinlock, a wait queue, and incoming/outgoing `midi_buffer` instances. It declares `line6_init_midi()` and `line6_midi_receive()`.

## Control flow
No executable flow exists. Runtime flow is implemented in `midi.c`, with `driver.c` invoking receive and initialization.

## Dependencies
It depends on ALSA rawmidi declarations and `midibuf.h`.

## Integration points
`struct usb_line6` holds a pointer to `snd_line6_midi`. MIDI-capable devices use it for control traffic and ALSA rawmidi exposure.

## Risks
The structure is shared by USB completion and rawmidi trigger paths. Callers must use the lock for buffer and active-send-URB state.

## Test/build signals
Compile-time signals include matching `struct usb_line6` forward visibility and ALSA rawmidi types. Runtime tests validate input/output substream toggling and buffer lifetime through rawmidi open/close.
