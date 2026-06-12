# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/octeon_mailbox.h

## Purpose

This header defines the LiquidIO PF/VF mailbox protocol, message layout, command identifiers, state machine flags, and public mailbox APIs.

## Important APIs/Data Structures

- `union octeon_mbox_message` packs a 64-bit mailbox header with type, response-needed flag, command, length, and six parameter bytes.
- `struct octeon_mbox_cmd` represents a whole mailbox transaction, including header, up to 32 data words, queue number, receive length/status, and optional completion callback.
- `enum octeon_mbox_state` describes the mailbox state machine: idle, request/response receiving, request/response received, response pending, and error.
- `struct octeon_mbox` stores per-queue mailbox registers, lock, state, pending request/response buffers, and poll work.
- Public APIs are `octeon_mbox_read()`, `octeon_mbox_write()`, `octeon_mbox_process_message()`, and `octeon_mbox_cancel()`.

## Control Flow

- A requester fills `struct octeon_mbox_cmd`, writes the header and data words, and optionally waits for a response callback.
- The receiver builds a command over one or more register reads. Once `recv_len` reaches `msg.s.len`, the state changes to request- or response-received.
- Response-needed requests keep the mailbox out of full idle until the response is written; one-way requests can return to idle after processing.
- Handshake constants `OCTEON_PFVFSIG`, `OCTEON_PFVFACK`, and `OCTEON_PFVFERR` mark ready, acknowledged, and error states in the shared registers.

## Dependencies

- Requires `struct octeon_device`, `struct cavium_wk`, and `struct oct_vf_stats` definitions from the broader LiquidIO driver.
- Uses Linux spinlocks and workqueue-compatible structures through included driver headers.
- Command values map to PF/VF SR-IOV control operations handled in `octeon_mailbox.c`.

## Integration Points

- VF activation, FLR requests, PF-changed VF MAC propagation, and VF statistics queries are protocol-level commands defined here.
- Device-specific setup code must populate `mbox_int_reg`, `mbox_write_reg`, and `mbox_read_reg` with the correct PF/VF register directions.
- Higher-level users can attach `octeon_mbox_callback_t` to asynchronous response transactions.

## Risks

- Bitfield layout is compiler and endian sensitive; both PF and VF sides must interpret the 64-bit header consistently.
- `len` includes the header word, while `data` holds only following payload words; off-by-one use can corrupt message assembly.
- Fixed-size payload storage requires validation by message producers.
- State flags are not mutually exclusive in type, so code must clear old state bits when transitioning.

## Test/Build Signals

- Build signal: all mailbox users must agree on `union octeon_mbox_message` size and `OCTEON_MBOX_DATA_MAX`.
- Runtime signal: ready/ack register transitions and callback status values prove basic mailbox health.
- Failure signal: mailbox state reaching `OCTEON_MBOX_STATE_ERROR` or callbacks with nonzero `recv_status` identify malformed sequencing or peer failure.
