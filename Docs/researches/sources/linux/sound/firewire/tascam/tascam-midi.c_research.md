# Research: sources/linux/sound/firewire/tascam/tascam-midi.c

## Purpose
This file exposes TASCAM hardware MIDI ports as ALSA rawmidi devices and connects rawmidi triggers to the asynchronous transaction layer.

## Important APIs/Data Structures
The exported API is `snd_tscm_create_midi_devices()`. It uses ALSA `struct snd_rawmidi_ops`, `struct snd_rawmidi_substream`, `struct snd_tscm`, and the outbound `snd_fw_async_midi_port` array initialized by transaction code.

## Control Flow
Capture open/close are no-ops; capture trigger stores or clears the active input substream under spinlock so the transaction handler can deliver incoming MIDI. Playback open initializes the selected async MIDI port. Playback trigger starts the outbound async worker when enabled. Playback drain finishes the port, cancels pending work, and clears error state. Device creation allocates rawmidi ports from the model spec and names hardware ports.

## Dependencies
The file depends on ALSA rawmidi APIs, Tascam model specs, lock fields in `struct snd_tscm`, and async MIDI helpers from `tascam-transaction.c`.

## Integration Points
`tascam.c` creates rawmidi devices after PCM. `tascam-transaction.c` receives inbound MIDI into `tx_midi_substreams` and sends outbound MIDI from `out_ports`.

## Risks
Trigger-off for playback does not call finish directly; cleanup is tied to drain/close behavior. The code has TODOs for virtual MIDI ports and only names hardware ports. Substream numbers must remain within model port counts and fixed max arrays.

## Test/Build Signals
Build coverage is through the Tascam module. Runtime signals include rawmidi port counts matching each model, incoming MIDI delivery through async writes, outgoing MIDI transactions, and drain completion.
