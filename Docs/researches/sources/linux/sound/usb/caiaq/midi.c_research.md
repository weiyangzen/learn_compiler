# Research: sources/linux/sound/usb/caiaq/midi.c

## Purpose
Implements ALSA raw MIDI support for CAIAQ devices over the shared EP1 command/MIDI path.

## Important APIs/data structures
Exports `snd_usb_caiaq_midi_init`, `snd_usb_caiaq_midi_handle_input`, and `snd_usb_caiaq_midi_output_done`. Uses `cdev->midi_out_urb`, `midi_out_buf`, rawmidi ops, and substream pointers in `struct snd_usb_caiaqdev`.

## Control flow
Init creates a rawmidi device with input/output counts from the firmware spec and installs ops only for available directions. Output trigger registers the substream and submits a MIDI write command packet when no output is active. Output completion clears active state and sends more queued bytes if possible. EP1 reply dispatch calls `snd_usb_caiaq_midi_handle_input`, which forwards bytes to the active input substream.

## Dependencies
Depends on ALSA rawmidi/core/PCM headers, Linux USB, `device.h`, and `midi.h`.

## Integration points
`device.c` initializes `midi_out_urb` and dispatches EP1 MIDI reads. `setup_card` calls MIDI init only when the device spec reports MIDI ports.

## Risks
Single active output URB serializes MIDI writes. The `port` argument is currently ignored. Input/output substream pointers are simple shared state without explicit locking.

## Test/build signals
Signals include rawmidi port counts matching device spec, EP1 MIDI write packets with length byte, output completion chaining, and input bytes delivered to userspace.
