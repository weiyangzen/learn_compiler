# Research: sources/linux/sound/usb/caiaq/midi.h

## Purpose
Declares CAIAQ MIDI initialization and EP1 MIDI callback helpers.

## Important APIs/data structures
Provides prototypes for `snd_usb_caiaq_midi_init`, `snd_usb_caiaq_midi_handle_input`, and `snd_usb_caiaq_midi_output_done`.

## Control flow
No implementation flow. The functions connect device-level EP1 dispatch and URB completion to the rawmidi subsystem.

## Dependencies
Requires USB URB and `struct snd_usb_caiaqdev` declarations through including source context.

## Integration points
`device.c` uses `snd_usb_caiaq_midi_output_done` as the MIDI output URB completion callback and calls `snd_usb_caiaq_midi_handle_input` from EP1 replies.

## Risks
Incorrect callback signature would break `usb_fill_bulk_urb` use in `device.c`. The init function must be called only after product/spec fields and the shared URB are initialized.

## Test/build signals
Build signal is linkage between `device.c` and `midi.c`. Runtime signal is MIDI input/output working for devices that report MIDI ports.
