# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/octeon_mailbox.c

## Purpose

This file implements LiquidIO PF/VF mailbox transport and command handling. It reads and writes 64-bit mailbox register messages, maintains per-queue mailbox state, dispatches PF-side VF requests, and invokes callbacks for completed responses.

## Important APIs/Data Structures

- `octeon_mbox_read()` consumes one mailbox word, assembles multiword requests or responses, acknowledges reads, and marks complete messages.
- `octeon_mbox_write()` serializes request/response writes through mailbox registers using `OCTEON_PFVFSIG` and `OCTEON_PFVFACK` handshakes.
- `octeon_mbox_process_message()` handles received responses, errors, and completed requests.
- `octeon_mbox_cancel()` cancels a pending response wait for a queue.
- `get_vf_stats()` aggregates Tx IQ and Rx DROQ statistics into an `oct_vf_stats` response payload.

## Control Flow

- Interrupt or polling code calls `octeon_mbox_read()` when a mailbox register changes. The function rejects handshake-only values, appends payload words, and returns whether a complete request or response is ready.
- `octeon_mbox_process_message()` examines mailbox state. Response completions copy `mbox_resp`, reset the state to idle, restore the read-side signature, and run the registered callback.
- Request completions copy `mbox_req`; one-way requests are immediately marked idle, while response-needed requests remain available for `octeon_mbox_write()`.
- `octeon_mbox_process_cmd()` handles PF-side commands: VF active handshake, VF FLR request, PF-changed VF MAC notification, and VF statistics query.
- Writes wait for the peer signature before the first word and for peer acknowledgements before subsequent words, timing out after repeated 1 ms waits.

## Dependencies

- Uses Linux PCI, netdevice, spinlock, timeout, and FLR APIs.
- Depends on LiquidIO structures from `octeon_mailbox.h`, `octeon_device.h`, `octeon_iq.h`, `octeon_droq.h`, `octeon_main.h`, and CN23xx PF helpers.
- Uses version constants and VF statistics structures from LiquidIO common headers.

## Integration Points

- PF/VF SR-IOV lifecycle uses `OCTEON_VF_ACTIVE`, `OCTEON_VF_FLR_REQUEST`, and `OCTEON_PF_CHANGED_VF_MACADDR`.
- Statistics requests integrate IQ and DROQ counters so the PF can return VF-visible traffic accounting.
- Callback-based responses let higher-level code issue asynchronous mailbox requests and receive status through `mbox_cmd->fn`.
- CN23xx VF MAC updates delegate to `octeon_pf_changed_vf_macaddr()` when applicable.

## Risks

- State transitions are bitmask-based; invalid interleavings can enter `OCTEON_MBOX_STATE_ERROR` and force callback failure.
- `msg.s.len` controls how many 64-bit words are copied into fixed `data[32]`; callers must keep mailbox lengths within `OCTEON_MBOX_DATA_MAX`.
- The write path sleeps while waiting for peer acknowledgements, so it must not be used from hard interrupt context.
- FLR handling trusts the DPI-ring-to-VF PCI device lookup; stale mappings would reset the wrong function.

## Test/Build Signals

- Build signal: this file depends on PF/VF mailbox register setup in the device-specific LiquidIO files.
- Runtime signal: successful VF startup should show an `OCTEON_VF_ACTIVE` exchange with version and handshake data returned.
- Failure signal: mailbox timeouts, `OCTEON_PFVFERR`, NACK-style callback status, or stuck non-idle mailbox state indicate handshake or peer-liveness problems.
