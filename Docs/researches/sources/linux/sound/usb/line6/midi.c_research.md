# Research: sources/linux/sound/usb/line6/midi.c

## Purpose
`midi.c` implements ALSA rawmidi support for Line 6 devices that transport control data as MIDI over USB interrupt endpoints.

## Important APIs/data structures
Public functions are `line6_init_midi()` and `line6_midi_receive()`. Internal operations include rawmidi input/output callbacks, `line6_midi_transmit()`, `send_midi_async()`, and URB completion `midi_sent()`. It uses `struct snd_line6_midi` and `struct midi_buffer`.

## Control flow
Initialization creates a duplex rawmidi device, allocates Line 6 MIDI state, initializes input/output buffers, and stores it on `usb_line6`. Output trigger peeks bytes from ALSA rawmidi, writes them to the outgoing MIDI buffer, reads complete/splittable MIDI messages, and sends each asynchronously. Completion frees URB resources, decrements active send count, transmits queued data when the pipeline drains, and wakes drain waiters. Input trigger toggles the receive substream; received data is passed to ALSA via `snd_rawmidi_receive()`.

## Dependencies
It depends on ALSA rawmidi APIs, USB interrupt URBs, `driver.h`, `midi.h`, and `midibuf.c` message framing.

## Integration points
`driver.c` feeds incoming USB control MIDI through `line6_midi_receive()` and initializes MIDI when device properties include `LINE6_CAP_CONTROL_MIDI`.

## Risks
`send_midi_async()` frees the URB but leaks `transfer_buffer` on submit error because the success completion owns that free path. Active URB counting and buffer access require the MIDI spinlock. Drain waits can be interrupted but return value is ignored.

## Test/build signals
Runtime signals include rawmidi device creation, successful duplex transmit/receive, no `usb_submit_urb failed` logs, and drain wakeups after active URBs reach zero.
