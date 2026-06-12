# Research: sources/linux/drivers/mfd/rave-sp.c

## Purpose

This file is the serdev MFD core for Zodiac Inflight Innovations RAVE supervisory processors. It implements framed UART transport with byte stuffing and variant checksums, exposes a synchronous command API, acknowledges and publishes MCU events through a notifier chain, discovers firmware/bootloader versions, and populates child devices from DT.

## Important APIs/Data Structures

- `struct rave_sp_deframer` tracks STX/DATA/escaped-data receive state and buffered deframed bytes.
- `struct rave_sp_reply` records expected reply code, ACK ID, payload length, destination buffer, and completion.
- `struct rave_sp_checksum` and `struct rave_sp_variant` select checksum algorithm and command translation/status behavior.
- `rave_sp_exec()` is the exported synchronous command API for children.
- `devm_rave_sp_register_event_notifier()` is the exported event subscription API for child drivers.

## Control Flow

- `rave_sp_probe()` reads `current-speed`, allocates state, selects variant data, initializes locks and notifier head, opens serdev, configures baud/flow/parity, retrieves version status, logs firmware/bootloader versions, and populates child nodes.
- `rave_sp_exec()` translates the generic command, increments ACK ID, installs an active reply under `reply_lock`, rewrites command and ACK ID in the caller buffer, writes a framed command, and waits up to one second for the matching reply.
- `rave_sp_write()` computes the variant checksum, emits STX, byte-stuffs payload and checksum, appends ETX, and writes over serdev.
- `rave_sp_receive_buf()` deframes streamed bytes, handles escape sequences and frame reset conditions, and calls `rave_sp_receive_frame()` on ETX.
- `rave_sp_receive_frame()` validates checksum and dispatches event frames to `rave_sp_receive_event()` or replies to `rave_sp_receive_reply()`.
- Events are acknowledged immediately and then delivered through the blocking notifier chain.

## Dependencies

- Depends on serdev, CRC-ITU-T, unaligned access helpers, completions, atomics, mutexes, blocking notifiers, OF platform population, and `<linux/mfd/rave-sp.h>`.
- Supports legacy, RDU1, and RDU2 variants with different checksum and command mapping rules.
- Child devices are populated from DT subnodes rather than static MFD cells.

## Integration Points

- Child drivers use `rave_sp_exec()` for MCU commands and `devm_rave_sp_register_event_notifier()` for asynchronous events.
- Variant compatibles such as `zii,rave-sp-rdu1` and `zii,rave-sp-rdu2` determine command translation and checksum length.
- Firmware and bootloader part-number strings are stored in the parent for diagnostic consumers.
- Event ACK code generation uses the same `rave_sp_reply_code()` transformation as replies.

## Risks

- The deframer intentionally resets and returns partial consumption on malformed frames; incorrect serdev re-callback behavior would drop or duplicate bytes.
- `rave_sp_exec()` modifies the caller's command buffer in place after translation and ACK-ID assignment.
- Only one synchronous command can be active because `bus_lock` serializes transactions and `sp->reply` is a single pointer.
- Payload length checks accept replies with payload length greater than expected, copying only the expected bytes.
- The version string includes a newline by construction, so consumers must avoid adding duplicate formatting assumptions.

## Test/Build Signals

- Build signal: exported command and notifier APIs must link for RAVE child drivers.
- Probe signal: missing `current-speed` fails probe; valid hardware logs firmware and bootloader versions or `unknown` if status retrieval fails.
- Protocol signal: debug hex dumps can show stuffed TX/RX frames; bad checksums and oversized frames are warned and dropped.
- Event signal: event frames should be ACKed and delivered to registered blocking notifiers.
