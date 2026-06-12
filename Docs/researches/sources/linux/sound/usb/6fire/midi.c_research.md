# Research: sources/linux/sound/usb/6fire/midi.c

## Purpose
Implements ALSA raw MIDI support for the 6Fire device using the shared communication endpoint protocol.

## Important APIs/data structures
Exports `usb6fire_midi_init`, `usb6fire_midi_abort`, and `usb6fire_midi_destroy`. Uses `struct midi_runtime`, a 64-byte output buffer, one output URB, rawmidi ops, and an input dispatch callback installed as `rt->in_received`.

## Control flow
Init allocates runtime/buffer, formats command prefix, initializes an outbound interrupt URB through `comm_rt->init_urb`, creates a duplex rawmidi device, and sets ops. Output trigger transmits data into buffer and submits the URB; completion drains more queued data or clears active output. Input trigger registers the receiving substream; comm receiver calls `in_received` to forward bytes.

## Dependencies
Depends on ALSA rawmidi, local `chip`, `comm`, and `midi` headers, USB URBs, spinlocks, and sleep for drain polling.

## Integration points
`comm.c` provides the transport and forwards inbound events. `chip.c` owns lifecycle and calls abort before destroy.

## Risks
The output path relies on a single in-flight URB and spinlock-protected substream pointer. Drain waits up to about one second. Destroy assumes the output URB has been poisoned or no longer races with buffer free.

## Test/build signals
Signals include rawmidi duplex device creation, successful MIDI output completion chaining, and inbound MIDI bytes received through comm endpoint marker `0x10`.
