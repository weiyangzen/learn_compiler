# Research: sources/linux/sound/firewire/fireface/ff-transaction.c

## Purpose

Handles Fireface asynchronous transactions for MIDI output to the device and MIDI/message input from the device.

## Important APIs and Data Structures

Important functions include `snd_ff_transaction_register()`, `snd_ff_transaction_reregister()`, `snd_ff_transaction_unregister()`, `transmit_midi_msg()`, and the address-handler callback `handle_msg()`. It uses per-port `fw_transaction`, work items, message buffers, next-send timestamps, and protocol callbacks.

## Control Flow

Registration allocates a local address range with a zero lower 32-bit offset, writes the high address to the device, and initializes MIDI work. Playback work fills a protocol-specific MIDI message, rate-limits by MIDI byte time, and sends a FireWire write request. Incoming transactions are acknowledged and delegated to the protocol handler under spinlock.

## Dependencies

Depends on FireWire async request APIs, `snd_fw_transaction()`, `rcode_is_permanent_error()`, ALSA rawmidi transmit APIs, and Fireface protocol callbacks.

## Integration Points

Connects `ff-midi.c` rawmidi playback and `ff-hwdep.c` message reads to model-specific protocol code. Bus-reset update reregisters the high address.

## Risks

Failure in `snd_ff_transaction_reregister()` after address allocation does not remove the handler in this function's immediate error path, relying on later card cleanup. MIDI work must not race substream close. Permanent FireWire errors latch per-port MIDI error state.

## Test and Build Signals

Signals include address allocation, high-address registration after bus reset, MIDI playback acknowledgements, retries on transient rcode failures, and incoming MIDI/hwdep events from the device.
