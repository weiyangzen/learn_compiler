# Research: sources/linux/drivers/platform/surface/aggregator/ssh_parser.c

## Purpose

This file implements zero-copy parsing and validation for Surface Aggregator SSH messages. It finds synchronization bytes, validates frame and payload CRCs, bounds message sizes, and extracts command headers and command payload spans for higher layers.

## Important APIs/Data Structures

- `sshp_find_syn()` searches a byte span for the SSH SYN marker and returns the remaining span starting at that marker or at a partial marker.
- `sshp_parse_frame()` validates an SSH frame, checks the frame-header CRC, checks the payload length against a caller-provided maximum, validates the payload CRC, and returns pointers to `struct ssh_frame` and payload data.
- `sshp_parse_command()` validates command payload minimum size and returns a `struct ssh_command` pointer plus command-data span.
- `sshp_validate_crc()` wraps `ssh_crc()` and compares against unaligned little-endian CRC fields.
- `sshp_starts_with_syn()` checks that a source span begins with the two-byte SSH sync marker.

## Control Flow

- RX code first calls `sshp_find_syn()` to align the parser to a message boundary.
- `sshp_parse_frame()` initializes output to empty, rejects invalid starts with `-ENOMSG`, returns success with `*frame == NULL` for incomplete data, and returns hard errors for bad CRC or oversize frames.
- On a complete valid frame, the parser returns a frame pointer into the caller-owned buffer and a payload span without copying.
- If the payload type is command, the request layer calls `sshp_parse_command()` to split the command header from any remaining command payload.

## Dependencies

- Uses unaligned little-endian helpers, device logging, compiler branch annotations, and Linux integer types.
- Uses protocol constants and structs from `<linux/surface_aggregator/serial_hub.h>`, including `SSH_MSG_SYN`, `SSH_MESSAGE_LENGTH()`, `struct ssh_frame`, `struct ssh_command`, and `ssh_crc()`.
- Uses `struct ssam_span` and parser buffer declarations from `ssh_parser.h`.

## Integration Points

- `ssh_packet_layer.c` uses `sshp_find_syn()` and `sshp_parse_frame()` in RX evaluation and error recovery.
- `ssh_request_layer.c` uses `sshp_parse_command()` after the packet layer has delivered a command payload.
- Device log messages from this file identify malformed serial input, incomplete frames, CRC failures, and valid parsed frames/commands.

## Risks

- The parser is zero-copy and returns pointers into the caller's mutable buffer; consumers must finish using those spans before dropping or shifting the buffer.
- `sshp_find_syn()` assumes the source length is nonzero because it indexes `src->ptr[src->len - 1]`; callers must avoid empty spans.
- A frame with valid header CRC but incomplete payload is not an error; callers must retain bytes and retry after more data arrives.
- Command parsing does not check the frame payload type; callers must perform that dispatch before invoking it.

## Test/Build Signals

- Unit-style signals include valid frame acceptance, invalid SYN returning `-ENOMSG`, incomplete frame returning zero with `frame == NULL`, bad CRC returning `-EBADMSG`, and oversize frame returning `-EMSGSIZE`.
- Integration signal: packet RX should recover after corrupted data by finding the next SYN and should only deliver payloads after both CRCs pass.
- Build signal: this file must compile wherever SSH protocol structs and offsets from the Surface Aggregator serial hub header are available.
