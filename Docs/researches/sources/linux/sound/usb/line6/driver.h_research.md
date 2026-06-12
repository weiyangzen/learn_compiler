# Research: sources/linux/sound/usb/line6/driver.h

## Purpose
`driver.h` defines the shared Line 6 device model, endpoint/property metadata, capabilities, constants, and core exported function prototypes.

## Important APIs/data structures
Key definitions include USB interval/buffer constants, Line 6 MIDI command constants, `line6_midi_id`, `struct line6_properties`, capability bits, and `struct usb_line6`. Function declarations cover sysex/raw messaging, vendor memory read/write, serial number read, probe/disconnect, and PM hooks.

## Control flow
No executable logic is present. The data structures guide common probe flow, control transport setup, MIDI/hwdep dispatch, delayed startup, and device-private callbacks.

## Dependencies
It includes Linux USB, mutex, kfifo, ALSA core, and local MIDI declarations.

## Integration points
Device-family modules provide `line6_properties` and private init callbacks to `line6_probe()`. `midi.c`, `pcm.c`, `capture.c`, and playback code share `struct usb_line6` and capability bits.

## Risks
Capability combinations drive which subsystems are initialized; invalid endpoint numbers or missing capability bits can produce null pointers or incorrect USB pipe setup. `STRUCT_KFIFO_REC_2` size depends on constants in this header.

## Test/build signals
Compile coverage catches structure field usage drift across Line 6 files. Runtime signals are correct endpoint selection, MIDI/hwdep availability, and PCM initialization according to capabilities.
