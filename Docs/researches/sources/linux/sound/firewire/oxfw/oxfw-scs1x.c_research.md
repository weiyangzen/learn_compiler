# Research: sources/linux/sound/firewire/oxfw/oxfw-scs1x.c

## Purpose
This file implements the Stanton SCS.1x special MIDI transport, which uses custom asynchronous FireWire transactions instead of the standard OXFW AM824 MIDI stream path.

## Important APIs/Data Structures
Exports are `snd_oxfw_scs1x_add()` and `snd_oxfw_scs1x_update()`. The private `struct fw_scs1x` contains a FireWire address handler, rawmidi input/output pointers, SysEx escape state, transaction state, a work item, idle wait queue, and a 64-byte packet buffer.

## Control Flow
Initialization allocates state, registers a high-memory address handler for incoming HSS1394 writes, writes that address to the device, and creates a duplex rawmidi device named for SCS.1x compatibility. Incoming packets are translated into MIDI bytes or escaped SysEx payloads. Playback work consumes rawmidi bytes, normalizes running status and SysEx escape sequences, sends FireWire block write requests to the device, and reschedules on completion or retry. Bus updates reregister the address.

## Dependencies
The file depends on FireWire address handlers and transactions, ALSA rawmidi APIs, workqueues, wait queues, and OXFW probe-time quirk selection.

## Integration Points
`oxfw.c` calls this for Stanton device IDs and sets the `SND_OXFW_QUIRK_SCS_TRANSACTION` quirk. It stores `struct fw_scs1x` in `oxfw->spec`, separate from speaker-control use of that field.

## Risks
The MIDI conversion logic is stateful and sensitive to malformed streams. `midi_playback_drain()` waits for `output_idle`, so a missed wakeup or permanent transaction condition could block. Address handler cleanup is tied to rawmidi private-free.

## Test/Build Signals
No local tests exist. Runtime validation includes SCS.1m/SCS.1d rawmidi enumeration, incoming HSS messages, outgoing MIDI/SysEx conversion, drain behavior, and bus-reset address restoration.
