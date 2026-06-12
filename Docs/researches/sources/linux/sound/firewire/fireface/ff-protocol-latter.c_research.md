# Research: sources/linux/sound/firewire/fireface/ff-protocol-latter.c

## Purpose

Implements the later Fireface protocol for UFX, UCX, and 802 devices, including clock/status parsing, fetch mode, resource allocation, session start/stop, status dumping, and compact MIDI packing.

## Important APIs and Data Structures

Exports `snd_ff_protocol_latter`. Key helpers are `parse_clock_bits()`, `latter_get_clock()`, `latter_switch_fetching_mode()`, `latter_allocate_resources()`, `latter_begin_session()`, `latter_finish_session()`, `latter_dump_status()`, `latter_handle_midi_msg()`, `calculate_message_bytes()`, and `latter_fill_midi_msg()`.

## Control Flow

Allocation writes an STF code for the requested rate, polls until the clock reports the new rate, maps the rate to a stream mode, and allocates tx/rx resources. Begin writes the tx/rx channel register and a model/rate-dependent start flag. MIDI receive decodes packed status/port/byte fields; transmit packs up to three MIDI bytes and tracks sysex state.

## Dependencies

Depends on `ff.h`, `snd_fw_transaction()`, `fw_iso_resources_*`, ALSA rawmidi, and shared clock labels from `ff-proc.c`.

## Integration Points

Selected by `ff.c` for UCX/UFX/802 specs and consumed by common Fireface stream, proc, hwdep, and transaction layers through protocol callbacks.

## Risks

UCX and UFX/802 status bit layouts differ, so unit-version branching is critical. Polling for rate change can time out. Sysex splitting must avoid consuming an end byte too early or userspace MIDI output corrupts.

## Test and Build Signals

Signals include correct referred-clock/proc output per model, successful rate switching and resource allocation, MIDI input/output correctness including sysex, and duplex stream start across multiplier modes.
