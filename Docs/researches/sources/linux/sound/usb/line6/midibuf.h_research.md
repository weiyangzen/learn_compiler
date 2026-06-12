# Research: sources/linux/sound/usb/line6/midibuf.h

## Purpose
`midibuf.h` declares the circular MIDI buffer type and operations used by the Line 6 MIDI layer.

## Important APIs/data structures
It defines read modes `LINE6_MIDIBUF_READ_TX` and `LINE6_MIDIBUF_READ_RX`, plus `struct midi_buffer` containing the byte buffer, size, split flag, read/write positions, full flag, and previous command. It declares init, reset, read, write, ignore, used/free, and destroy functions.

## Control flow
The header has no executable logic. The buffer is initialized by MIDI setup, written by USB or rawmidi producer paths, read by MIDI framing/USB transmit paths, and destroyed with rawmidi private data.

## Dependencies
No external headers are included here; users must provide basic integer and allocation context via implementation or including files.

## Integration points
`midi.h` embeds two `midi_buffer` objects in `struct snd_line6_midi`. `midi.c` and `driver.c` call the operations under the MIDI spinlock.

## Risks
The API does not encode locking or ownership. Misusing read mode can skip RX-specific device corrections or apply them on TX. Destroy only frees `buf`; callers own the container.

## Test/build signals
Compile-time signals are simple declaration consistency. Runtime validation comes from stable rawmidi transfer under fragmented, wrapped, and incomplete MIDI messages.
