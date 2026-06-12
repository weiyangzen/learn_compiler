# Research: sources/linux/drivers/platform/surface/aggregator/ssh_msgb.h

## Purpose
`ssh_msgb.h` provides inline message-builder helpers for Surface Serial Hub frames. It serializes SYN bytes, frame headers, ACK/NAK frames, command payloads, and CRCs into caller-provided buffers.

## Important APIs and Data Structures
- `struct msgbuf` tracks the beginning, end, and current write pointer of a buffer.
- `msgb_init()` initializes a message buffer over backing memory.
- `msgb_bytes_used()` reports serialized length.
- Internal push helpers write little-endian u8/u16 values.
- `msgb_push_syn()`, `msgb_push_frame()`, `msgb_push_ack()`, `msgb_push_nak()`, and `msgb_push_cmd()` serialize SSH protocol units.
- `msgb_push_crc()` computes and appends protocol CRC via `ssh_crc()`.

## Control Flow
Command serialization starts with SYN, writes a data-sequence frame with payload length and sequence ID, writes the SSH command header fields from `struct ssam_request`, appends request payload bytes, then appends a CRC over the command header plus payload. ACK and NAK serialization similarly write SYN, a zero-length frame, and a payload CRC.

## Dependencies
- Includes `<linux/unaligned.h>` for `put_unaligned_le16()`.
- Includes public SSAM controller and serial hub headers for request and SSH protocol constants.
- Depends on `ssh_crc()` and constants such as `SSH_MSG_SYN`, `SSH_FRAME_TYPE_ACK`, `SSH_FRAME_TYPE_NAK`, `SSH_FRAME_TYPE_DATA_SEQ`, `SSH_PLD_TYPE_CMD`, and `SSAM_SSH_TID_HOST`.

## Integration Points
- Used by the SSH request/packet transport implementation and `controller.c` request submission path.
- Consumes `struct ssam_request` fields: target category, target ID, instance ID, command ID, payload pointer, and payload length.
- Produces byte streams ultimately written through the serdev transport.

## Risks
- `msgb_push_buf()` does not perform a bounds check; callers must size buffers correctly before appending payloads.
- Several helpers use `WARN_ON()` and return early on overflow, which can leave a partially written buffer if the caller continues.
- Correct little-endian layout and CRC coverage are protocol-critical.

## Test and Build Signals
- Building the Surface Aggregator module validates inline helper dependencies and protocol constants.
- Unit-style validation would compare generated ACK/NAK/CMD byte sequences and CRCs against known-good SSH frames.
- Runtime request success through the EC validates command-frame serialization.
