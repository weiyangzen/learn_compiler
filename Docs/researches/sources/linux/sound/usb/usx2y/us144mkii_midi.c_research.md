# Research: sources/linux/sound/usb/usx2y/us144mkii_midi.c

## Purpose
This file implements ALSA rawmidi support for the US-144MKII driver. It adapts the device's proprietary 9-byte padded USB MIDI framing to ALSA raw MIDI streams for both input and output.

## Important APIs/Data Structures
It exports `tascam_midi_in_urb_complete()`, `tascam_midi_out_urb_complete()`, and `tascam_create_midi()`. It uses `midi_in_fifo`, `midi_in_lock`, `midi_out_lock`, `midi_out_urbs_in_flight`, rawmidi substream pointers, active flags, MIDI URB arrays, and MIDI work items in `struct tascam_card`.

## Control Flow
Input open stores the rawmidi input substream. Input trigger resets the FIFO and submits all MIDI IN URBs; completions push raw bytes into the FIFO, schedule work, and resubmit. The input work handler drains 9-byte units, removes `0xfd` padding from the first 8 bytes, and forwards clean MIDI bytes to ALSA. Output trigger marks output active and schedules work. The output worker finds a free URB, pulls up to 8 ALSA bytes, pads with `0xfd`, sets byte 8 to `0xe0`, submits the URB, and relies on completion to clear the in-flight bit and reschedule.

## Dependencies
It depends on ALSA rawmidi APIs, Linux kfifo/spinlock/workqueue/USB APIs, and URBs allocated in `us144mkii.c`.

## Integration Points
`tascam_create_midi()` is called from probe and installs input/output rawmidi ops. Suspend/disconnect cancel both MIDI work items and kill MIDI anchors. The error timer can reschedule MIDI work when active.

## Risks
`midi_in_close()` and `midi_out_close()` do not clear substream pointers. `midi_out_drain()` polls in-flight bits without a lock. The output worker holds `midi_out_lock` while calling ALSA transmit helpers, so lock-context expectations matter. MIDI framing is device-specific and minimally validated.

## Test/Build Signals
Build signals include rawmidi callback linkage and kfifo APIs. Runtime tests should cover `amidi` input/output, dense MIDI streams, drain/close during active output, disconnect while URBs are in flight, and padding-byte correctness.
