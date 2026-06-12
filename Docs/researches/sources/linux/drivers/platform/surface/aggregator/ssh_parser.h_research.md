# Research: sources/linux/drivers/platform/surface/aggregator/ssh_parser.h

## Purpose

This header defines the parser buffer utility type and the public parsing functions for Surface Aggregator SSH frames and command payloads. It provides small inline helpers for allocation, FIFO ingestion, span creation, and dropping consumed bytes.

## Important APIs/Data Structures

- `struct sshp_buf` stores a backing pointer, used length, and capacity for incremental RX parsing.
- `sshp_buf_init()`, `sshp_buf_alloc()`, and `sshp_buf_free()` manage parser buffer storage.
- `sshp_buf_drop()` removes consumed bytes from the front of the buffer via `memmove()`.
- `sshp_buf_read_from_fifo()` drains as much data as possible from a `kfifo` into unused buffer capacity.
- `sshp_buf_span_from()` creates an `ssam_span` view into the buffer at a caller-supplied offset.
- Public parser declarations are `sshp_find_syn()`, `sshp_parse_frame()`, and `sshp_parse_command()`.

## Control Flow

- The packet RX thread allocates and owns one `sshp_buf`, fills it from an RX FIFO, creates spans at increasing offsets, and drops consumed data after parsing stalls or empties the buffer.
- Frame parsing is separated from command parsing so non-command frame payloads can be handled or rejected by callers.
- Buffer helper functions never own protocol state; they only maintain contiguous bytes for the parser.

## Dependencies

- Uses Linux device, kfifo, slab, and type headers.
- Uses `<linux/surface_aggregator/serial_hub.h>` for `struct ssam_span`, `struct ssh_frame`, and `struct ssh_command`.
- The inline helpers rely on kernel memory allocation and FIFO primitives.

## Integration Points

- `ssh_packet_layer.c` uses all buffer helpers for its RX thread and frame parser loop.
- `ssh_request_layer.c` consumes the public command parser for command payloads delivered by the packet layer.
- `sshp_buf_read_from_fifo()` couples parser buffer capacity directly to the packet layer's RX FIFO behavior.

## Risks

- `sshp_buf_drop()` trusts `n <= buf->len`; invalid callers can underflow the length or copy out of bounds.
- `sshp_buf_span_from()` explicitly does not validate the offset and requires the caller to guarantee it is within the used buffer.
- `sshp_buf_read_from_fifo()` can only append up to remaining capacity; callers need recovery behavior if incoming data exceeds parser capacity.
- The include guard closing comment has a lowercase `h`, which is harmless but may be confusing when scanning for guard consistency.

## Test/Build Signals

- Build signal: both parser and packet layer should compile with this header included from C and header contexts.
- Runtime signal: incremental RX should preserve partial messages across reads, drop only consumed bytes, and avoid buffer growth beyond capacity.
- Edge-case signal: empty FIFO reads, partial SYN bytes, and incomplete frames should leave the parser buffer in a retryable state.
