# Research: sources/linux/sound/core/ump.c

## Purpose

`ump.c` implements ALSA core support for Universal MIDI Packet endpoints. It wraps UMP devices as rawmidi instances, manages endpoint and function-block metadata, parses UMP stream messages, exposes UMP-specific ioctls and procfs output, integrates with the sequencer, and optionally creates legacy MIDI 1.0 rawmidi views backed by UMP conversion.

## Important APIs/Data Structures

- `struct snd_ump_endpoint` is the main endpoint object and embeds `struct snd_rawmidi`.
- `struct snd_ump_block` describes a UMP function block and is kept on `ump->block_list`.
- `struct snd_ump_group` entries in `ump->groups[]` cache direction, active state, MIDI 1.0 flags, and names per UMP group.
- Exported APIs include `snd_ump_endpoint_new()`, `snd_ump_receive_ump_val()`, `snd_ump_receive()`, `snd_ump_transmit()`, `snd_ump_block_new()`, `snd_ump_update_group_attrs()`, `snd_ump_switch_protocol()`, `snd_ump_parse_endpoint()`, and legacy rawmidi creation helpers when enabled.
- Rawmidi ops are provided for native UMP input/output and, under `CONFIG_SND_UMP_LEGACY_RAWMIDI`, for per-group legacy rawmidi devices.
- UMP stream-message handlers update endpoint info, device info, names, product IDs, stream configuration, function-block info, and function-block names.

## Control Flow

`snd_ump_endpoint_new()` allocates an endpoint, initializes block lists, locks, waitqueues, rawmidi core state, UMP info fields, rawmidi ops, and optional legacy locks. Device registration optionally creates a sequencer device associated with the UMP endpoint.

Native rawmidi open/close/trigger/drain callbacks delegate to driver-provided `ump->ops`. Incoming device data enters through `snd_ump_receive()`, which assembles complete UMP messages word by word, handles stream messages, passes packets to sequencer input, converts to legacy input streams when configured, and finally forwards bytes to the native rawmidi input substream. Outgoing data is read from the native rawmidi output substream by `snd_ump_transmit()`; if no native data is pending, legacy output streams can be converted into UMP packets.

Endpoint parsing uses `snd_ump_parse_endpoint()`. It opens an internal rawmidi output stream, sends UMP discovery requests, waits up to 500 ms for matching stream responses, fills endpoint metadata, selects a default protocol if needed, creates function blocks from function-block info replies, updates group attributes, marks the endpoint parsed, and closes the internal stream.

When legacy rawmidi support is enabled, the file maps usable UMP groups to legacy substreams. Legacy output opens a kernel UMP output stream on first use, converts MIDI bytes through `snd_ump_convert_to_ump()`, and feeds packets to the device. Legacy input converts completed UMP packets through `snd_ump_convert_from_ump()` and delivers bytes to the mapped legacy rawmidi substream.

## Dependencies

- ALSA rawmidi, UMP, and conversion headers: `<sound/rawmidi.h>`, `<sound/ump.h>`, and `<sound/ump_convert.h>`.
- Optional sequencer integration depends on `CONFIG_SND_SEQUENCER`.
- Optional legacy rawmidi integration depends on `CONFIG_SND_UMP_LEGACY_RAWMIDI` and `ump_convert.c`.
- Uses kernel list, mutex, spinlock, waitqueue, user-copy, and string-sanitization helpers.

## Integration Points

- UMP-capable drivers create endpoints with `snd_ump_endpoint_new()`, set low-level `ump->ops`, create blocks, parse endpoint data, and call `snd_ump_receive()`/`snd_ump_transmit()`.
- ALSA rawmidi exposes native UMP device nodes and UMP-specific endpoint/block ioctls.
- ALSA sequencer can receive UMP input and be notified about endpoint, function-block, and protocol changes.
- Procfs augments rawmidi information with endpoint and function-block metadata.
- Legacy rawmidi views provide compatibility for MIDI 1.0 userspace clients.

## Risks

- Stream-message parsing assumes complete 4-word stream messages; malformed devices can time out discovery or report inconsistent block data.
- Endpoint and block string handling strips nonprintable bytes, but name assembly still depends on correct stream-message format ordering.
- Protocol switching is masked by capabilities; invalid or missing capability bits can leave devices in an unexpected MIDI 1.0/MIDI 2.0 mode.
- Legacy conversion shares state per group and must keep spinlock coverage around rawmidi substream arrays.
- Static function blocks intentionally ignore later updates; dynamic devices rely on change notification to keep groups, legacy names, and sequencer state synchronized.

## Test/Build Signals

- Build combinations should include UMP alone, UMP plus sequencer, and UMP plus legacy rawmidi.
- Discovery tests should validate endpoint info, device info, endpoint/product names, stream config, function-block creation, and timeout behavior.
- Runtime tests should cover native UMP input/output, UMP-specific ioctls, proc output, sequencer notifications, protocol switching, and legacy per-group rawmidi conversion.
- Negative tests should cover invalid block IDs, inactive legacy groups, duplicate block creation, and non-duplex endpoints that cannot be parsed.
