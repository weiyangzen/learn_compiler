# Research: sources/linux/sound/usb/6fire/comm.c

## Purpose
Implements the 6Fire control communication transport over USB interrupt endpoint 1 and dispatches inbound MIDI event payloads to the MIDI runtime.

## Important APIs/data structures
Exports `usb6fire_comm_init`, `usb6fire_comm_abort`, and `usb6fire_comm_destroy`. Fills function pointers in `struct comm_runtime`: `init_urb`, `write8`, and `write16`.

## Control flow
Init allocates runtime and a 64-byte receiver buffer, initializes a permanent interrupt IN URB, and submits it. The receiver handler recognizes MIDI event marker `0x10`, forwards payload bytes to `midi_rt->in_received`, then resubmits unless the chip is shutting down. Write helpers allocate a command buffer, format request variants, and send via `usb_interrupt_msg`.

## Dependencies
Depends on `comm.h`, `chip.h`, `midi.h`, Linux USB interrupt messaging, and allocation APIs.

## Integration points
MIDI output uses `comm_runtime->init_urb` to build its outbound command URB. Control code uses `write8/write16` for mixer, clock, channel, and streaming updates.

## Risks
Command formatting is device-protocol-specific and length-sensitive. Receiver resubmission happens in atomic context. Destroy assumes abort/poison has stopped callbacks before freeing `receiver_buffer`.

## Test/build signals
Runtime signals are successful receiver URB submission, stable resubmission during MIDI input, correct command lengths, and no callbacks after `usb6fire_comm_abort`.
