# Research: sources/linux/sound/firewire/fireface/ff-protocol-former.c

## Purpose

Implements the Fireface 'former' protocols for FF800 and FF400, covering clock parsing, fetch mode control, status dumping, MIDI packet formats, isochronous resource allocation, and session register programming.

## Important APIs and Data Structures

Exports `snd_ff_protocol_ff800` and `snd_ff_protocol_ff400`. Important helpers include `parse_clock_bits()`, `former_get_clock()`, `former_switch_fetching_mode()`, `former_dump_status()`, `former_fill_midi_msg()`, `ff800_allocate_resources()`, `ff400_allocate_resources()`, begin/finish session functions, and FF400 message parser/copy functions.

## Control Flow

Common code parses clock config and status registers. FF800 programs sample transfer frequency, allocates only the rx Linux resource, asks the device for tx channel, and starts communication. FF400 restricts channels to 0-7, allocates both directions, writes rx/tx packet formats, and starts/stops communication. MIDI receive events are parsed per model.

## Dependencies

Depends on `ff.h`, `snd_fw_transaction()`, `fw_iso_resources_*`, `amdtp_stream_get_max_payload()`, ALSA rawmidi, and ALSA FireWire FF400 event structs.

## Integration Points

Selected by `ff.c` through `struct snd_ff_spec` for FF800/FF400. It plugs into `ff-stream.c`, `ff-transaction.c`, `ff-hwdep.c`, and `ff-proc.c` via the `snd_ff_protocol` callback table.

## Risks

Register layouts are model-specific and partially documented in comments. FF800 tx resource handling is a makeshift with `allocated` false, so cleanup differs from normal resources. FF400 ring parser can overwrite unread events if userspace lags.

## Test and Build Signals

Signals include status dump correctness, MIDI byte transfer in both directions, FF400 hwdep message delivery, resource allocation within channel restrictions, and streaming startup at low/mid/high rates.
