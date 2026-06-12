# Research: sources/linux/sound/firewire/tascam/tascam-transaction.c

## Purpose
This file implements TASCAM asynchronous FireWire MIDI transactions: outbound MIDI packing/sending, inbound MIDI address handling, and registration of the host notification address with the device.

## Important APIs/Data Structures
Exports are `snd_fw_async_midi_port_init()`, `snd_tscm_transaction_register()`, `snd_tscm_transaction_reregister()`, and `snd_tscm_transaction_unregister()`. Important private helpers operate on `struct snd_fw_async_midi_port`, which tracks running status, SysEx state, transaction timing, and rawmidi substream state.

## Control Flow
Outbound work peeks rawmidi bytes, builds a four-byte labeled message, handles running status and SysEx chunking, schedules transactions at MIDI wire-rate timing, and acknowledges bytes on completion. Inbound handler receives one or more two-quadlet MIDI messages at the registered address, chooses the port from the label nibble, determines message length, and delivers bytes to active capture substreams. Registration installs an address handler, writes the address to device registers, enables messaging and LED state, and initializes outbound work items. Unregistration disables LED/messaging, clears address registers, and removes the handler.

## Dependencies
The file depends on FireWire transactions/address handlers, ALSA rawmidi transmit/receive APIs, Linux workqueues, ktime helpers, and TASCAM register offsets.

## Integration Points
`tascam.c` registers/unregisters transactions at card lifetime and reregisters after bus reset. `tascam-midi.c` starts/stops outbound ports and selects inbound capture substreams. The hwdep/state paths are separate from this MIDI transaction path.

## Risks
MIDI packing is stateful and can stall if incomplete SysEx chunks are repeatedly unavailable. Permanent FireWire errors set a port error flag until finish/reopen. The inbound handler always responds complete even when data is ignored for an invalid port.

## Test/Build Signals
Build coverage is through the Tascam module. Runtime signals include MIDI input/output across all hardware ports, SysEx handling, timing-sensitive outbound transmission, LED/messaging register behavior, and recovery after bus reset.
