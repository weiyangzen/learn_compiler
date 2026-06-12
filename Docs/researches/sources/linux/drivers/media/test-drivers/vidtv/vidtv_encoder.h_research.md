# Research: sources/linux/drivers/media/test-drivers/vidtv/vidtv_encoder.h

## Purpose

This header defines vidtv's generic encoder abstraction and access-unit representation. Encoders generate elementary-stream payloads that the mux later packetizes into PES and TS packets.

## Important APIs/Data Structures

- `enum vidtv_encoder_id` currently defines `S302M` as the concrete encoder id.
- `struct vidtv_access_unit` describes one payload unit with sample count, PTS/DTS, byte length, buffer offset, and linked-list pointer.
- `enum musical_notes` lists frequency constants used by the tone-generation source for audio encoders.
- `struct vidtv_encoder` stores encoder identity, buffers, sample counters, access-unit list, source buffer state, stream metadata, callbacks, timing rate, and chain linkage.

## Control Flow

- Channel initialization creates concrete encoders and links them into a channel.
- The mux calls each encoder's `encode()` callback to fill `encoder_buf` and produce access units.
- The mux packetizes each access unit using `stream_id`, `es_pid`, PTS/DTS fields, and encoder id, then calls `clear()` to reset emitted state.
- Channel teardown calls each encoder's `destroy()` callback.

## Dependencies

- Linux integer types and big-endian integer annotations.
- Concrete encoder implementations, such as S302M, fill callbacks and context.

## Integration Points

- `vidtv_channel` owns encoder chains.
- `vidtv_mux.c` consumes encoder buffers/access units and uses `vidtv_pes.c` for packetization.
- `vidtv_pes.c` uses `S302M` to choose private stream handling.

## Risks

- Callback ownership is manual; missing `clear()` or `destroy()` behavior can leak access units or reuse stale payload data.
- `stream_id` and `es_pid` are stored as big-endian values and converted by mux code, so new encoders must follow the same convention.
- The `sync` pointer is declared as an encoder pointer rather than a callback; users must inspect concrete encoder expectations before extending synchronization behavior.

## Test/Build Signals

- Compile signal is successful inclusion by channel, mux, PES, and concrete encoder files.
- Runtime signal is that every stream in PMT has a corresponding encoder producing access units with monotonically meaningful PTS values and valid elementary-stream PIDs.
